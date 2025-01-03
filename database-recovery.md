Mysqlbinlog

https://dev.mysql.com/doc/refman/8.4/en/binary-log.html

$> mysqlbinlog log_file | mysql -h server_name

mysqlbinlog --start-position=637424877  --stop-position=637806267 WIN-M1TU6HKVA91-bin.000084 | mysql -ukhangal -pKhangaL@123&


SET SQL_LOG_BIN = 'OFF'

mysqlbinlog --base64-output=DECODE-ROWS --verbose --start-datetime="2024-12-05 00:58:50" --stop-datetime="2024-12-05 18:48:29" WIN-M1TU6HKVA91-bin.000084 > readable84_time005850_184829.sql

SET SQL_LOG_BIN = 'ON'



