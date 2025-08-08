### Cải tiến giao diện góp ý

Nếu site của bạn có themes/ten-theme/modules/laws/theme.php thì cập nhật như:
- [Ở đây](https://github.com/nukeviet/module-laws/commit/77e4f8a61e6388788916153a001ac4e6c28d558f#diff-3b0d669827e7dc57bdd701985ef6c822497396417032df0bcf187115f0647cca)

Nếu site của bạn có themes/ten-theme/modules/laws/list.tpl thì cập nhật như:
- [Ở đây](https://github.com/nukeviet/module-laws/commit/30980939a82d086dcd2e7871cb895627ae342b76#diff-3ad4b427c24c2013c63a747ac762e39d154039112667d0b1cee98cae709ad3fe)
- [Và ở đây](https://github.com/nukeviet/module-laws/commit/77e4f8a61e6388788916153a001ac4e6c28d558f#diff-3ad4b427c24c2013c63a747ac762e39d154039112667d0b1cee98cae709ad3fe)

### Tăng số kí tự nội dung văn bản

```sql
ALTER TABLE `nv4_vi_laws_row` CHANGE `bodytext` `bodytext` MEDIUMTEXT NOT NULL;
```