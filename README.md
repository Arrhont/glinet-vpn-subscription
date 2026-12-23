# Подписка для GL.iNet

[Скопировать адрес subscription.txt](https://raw.githubusercontent.com/Arrhont/glinet-vpn-subscription/main/subscription.txt)

В GL.iNet открой **VPN Dashboard → Policy Mode**. В настройках туннеля выбери **To → Specified Domain / IP List → Subscription URL**, вставь адрес и нажми **Detect**. Выбери **Via → Use VPN** и сохрани изменения.

## Источники

- [Russia Inside (Kvas)](https://raw.githubusercontent.com/itdoginfo/allow-domains/main/Russia/inside-kvas.lst)
- [IPv4-подсети Telegram](https://raw.githubusercontent.com/itdoginfo/allow-domains/main/Subnets/IPv4/telegram.lst)
- [Домены и CDN Кинопаба](https://raw.githubusercontent.com/zerikc/router/main/07-kinopub.txt)

[GitHub Actions](../../actions/workflows/refresh.yml) проверяет все три источника ежедневно в 02:27 UTC. Повторяющиеся записи удаляются. Файл обновляется только после успешной проверки всех источников. Обновление также можно запустить вручную через **Run workflow**.
