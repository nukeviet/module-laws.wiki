# Thêm bảng quản lý admin

```sql
CREATE TABLE nv4_vi_laws_admins(
  userid int(11) unsigned NOT NULL DEFAULT '0',
  catid smallint(4) NOT NULL DEFAULT '0',
  admin tinyint(4) NOT NULL DEFAULT '0',
  add_content tinyint(4) NOT NULL DEFAULT '0',
  edit_content tinyint(4) NOT NULL DEFAULT '0',
  del_content tinyint(4) NOT NULL DEFAULT '0',
  UNIQUE KEY userid (userid, catid)
) ENGINE=MyISAM;
```
 
# Thay đổi cấu trúc bảng cat

> Cần code cập nhật các thể loại cũ sang

```sql
ALTER TABLE nv4_vi_laws_cat ADD sort SMALLINT(5) NOT NULL DEFAULT '0' AFTER weight; 
ALTER TABLE nv4_vi_laws_cat ADD lev SMALLINT(5) NOT NULL DEFAULT '0' AFTER sort;
```
