# MTProto Raw Calls

MTProto-вызовы используют префикс `mt_` и проходят через `MTNet._rpc_call()`.

## Префикс mt_

Любой метод, начинающийся с `mt_`, маршрутизируется в MTProto транспорт:

```python
await app.mt_get_dialogs(limit=50)
await app.mt_get_history(chat_id=123, limit=100)
await app.mt_send_reaction(chat_id=456, msg_id=789, reaction="👍")
```

## _rpc_call()

Сердце MTProto-коммуникации:

```python
async def _rpc_call(self, act: str, **kw: Any) -> dict[str, Any]:
    loop = asyncio.get_running_loop()
    fut: asyncio.Future[dict[str, Any]] = loop.create_future()
    req_msg_id = self.msg_ids.next()
    obj = {'act': act}
    obj.update({k: v for k, v in kw.items() if v is not None})
    self.pending[req_msg_id] = (fut, obj)
    await self.send(obj, req_msg_id=req_msg_id)
    return await asyncio.wait_for(fut, timeout=30.0)
```

Механизм:
1. Создаётся `asyncio.Future`
2. Генерируется `msg_id` через `MsgIdGen`
3. Запрос сохраняется в `self.pending` — словарь `{msg_id: (future, raw_object)}`
4. Вызывается `self.send()` — шифрование AES-IGE и отправка
5. Ожидание через `asyncio.wait_for(fut, timeout=30.0)`

## pending dict

```python
self.pending: dict[int, tuple[asyncio.Future[dict[str, Any]], dict[str, Any]]] = {}
```

Ответы приходят асинхронно в `_handle_encrypted_packet()`. Когда приходит `rpc_result` (cid `0xf35c6d01`), извлекается `req_msg_id`, находится соответствующий `Future` в `pending`, и он резолвится:

```python
if cid == 0xf35c6d01:
    req_msg_id = rm.i64()
    result = inner[12:]
    entry = self.pending.pop(req_msg_id, None)
    fut = entry[0] if isinstance(entry, tuple) else entry
    if fut and not fut.done():
        parsed = self._parse_rpc_result(result)
        fut.set_result(parsed)
```

## 30-секундный таймаут

Если ответ не приходит за 30 секунд, `asyncio.wait_for` выбрасывает `TimeoutError`, и запись удаляется из `pending`:

```python
except asyncio.TimeoutError:
    self.pending.pop(req_msg_id, None)
    raise TimeoutError(f'no response for act={act} msg_id={req_msg_id}')
```

## 2FA через _auth_check_password_flow

```python
async def _auth_check_password_flow(self, password: str, api_id: int) -> dict[str, Any]:
    state = await self._rpc_call('account_get_password', api_id=api_id)
    # ... проверка has_password, извлечение algo/srp_B/srp_id ...
    srp_id, a_pub, m1 = _compute_password_check(state, password)
    return await self._rpc_call('auth_check_password_srp', srp_id=srp_id, A=a_pub, M1=m1, api_id=api_id)
```

## DC Migration Retry

`_mt_req_with_migrate` в `security.py` обрабатывает ошибки `PHONE_MIGRATE_X` / `NETWORK_MIGRATE_X`, автоматически переподключаясь к нужному DC и повторяя запрос:

```python
async def _mt_req_with_migrate(app, act, **kw):
    while True:
        res = await app.mt_req(act, **kw)
        err = _extract_error(res) or ""
        dc_id = _extract_migrate_dc(err)
        if dc_id is None:
            return res
        # переключение на новый DC и повтор
        endpoint = pick_dc_endpoint(dc_map, preferred_dc=dc_id)
        await app.mt.close()
        app.mt.host = endpoint.host
        app.mt.port = endpoint.port
        # сброс auth_key и переподключение
        ...
```
