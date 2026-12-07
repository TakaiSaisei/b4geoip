# b4geoip

b4geoip публикует v2ray/Xray файл `geoip.dat`.

За основу берётся `geoip.dat` из [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) со всеми его категориями (страны, `private`, `google`, `telegram`, `cloudflare` и т.д.).

Сверху добавляются ASN из [`config.json`](config.json): для каждого провайдера категория `geoip:<провайдер>` со всеми его ASN и для каждого ASN отдельная категория `geoip:as<номер>`. Префиксы берутся из RIPE.

- `geoip:amazon`
  - `geoip:as16509` — [AS16509](https://ipinfo.io/AS16509)
- `geoip:cdn77`
  - `geoip:as60068` — [AS60068](https://ipinfo.io/AS60068)
  - `geoip:as212238` — [AS212238](https://ipinfo.io/AS212238)
- `geoip:hetzner`
  - `geoip:as24940` — [AS24940](https://ipinfo.io/AS24940)

Прямые ссылки на последнюю версию (обновляются раз в день):

```text
https://github.com/TakaiSaisei/b4geoip/releases/latest/download/geoip.dat
https://raw.githubusercontent.com/TakaiSaisei/b4geoip/release/geoip.dat
```

Рядом с файлом публикуется `geoip.dat.sha256sum` с контрольной суммой.
