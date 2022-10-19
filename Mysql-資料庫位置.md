
MySQL 的資料庫檔案在 Ubuntu 上，
一般都是放在**「/var/lib/mysql」**裡，
但是，實際的位置還是要看放在 **/etc/mysql 裡的 my.cnf** 這個檔，裡面有個**「datadir」** 的參數，是以這個參數的設定為準的哩 !