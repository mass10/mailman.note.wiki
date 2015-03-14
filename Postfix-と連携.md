##設定

MTA を宣言する

```
# vi /usr/lib/mailman/Mailman/mm_cfg.py
```

次の行を終端に追記

> MTA = 'Postfix'

aliases を作成。このコマンドの実行には8秒くらいかかる。

```
# /usr/lib/mailman/bin/genaliases
```

```
[root@xmta data]# n /etc/mailman/
合計 32
-rw-r--r--. 1 root mailman 14100 2012-11-21 09:11:11.000000000 +0900 sitelist.cfg
lrwxrwxrwx. 1 root mailman    34 2015-03-14 09:18:39.254626717 +0900 mm_cfg.py -> /usr/lib/mailman/Mailman/mm_cfg.py
-rw-rw----. 1 root mailman   355 2015-03-14 11:40:20.346018131 +0900 aliases
-rw-r-----. 1 root mailman 12288 2015-03-14 11:40:26.058952314 +0900 aliases.db
```





##参考

- http://www.gnu.org/software/mailman/mailman-install/postfix-integration.html
