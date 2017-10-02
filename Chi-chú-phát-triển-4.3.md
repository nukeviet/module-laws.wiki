Chi chú phát triển module cho bản NukeViet 4.3
## Thêm một số cấu hình cho phần comment
```sql
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES
('vi', 'laws', 'view_comm', '6'),
('vi', 'laws', 'allowed_comm', '6'),
('vi', 'laws', 'auto_postcomm', '0'),
('vi', 'laws', 'setcomm', '4'),
('vi', 'laws', 'activecomm', '0'),
('vi', 'laws', 'emailcomm', '0'),
('vi', 'laws', 'adminscomm', ''),
('vi', 'laws', 'sortcomm', '0'),
('vi', 'laws', 'captcha', '1'),
('vi', 'laws', 'perpagecomm', '5'),
('vi', 'laws', 'timeoutcomm', '360');
```
##Thêm bảng Ủy ban thẩm tra
```sql
CREATE TABLE IF NOT EXISTS `nv4_vi_laws_examine` (
  `id` int(11) NOT NULL,
  `title` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `weight` smallint(4) NOT NULL,
  PRIMARY KEY (id)
) ENGINE=InnoDB;
```
## Thêm bốn trường dữ liệu tại bảng nv4_vi_laws_row:
```sql
ALTER TABLE `nv4_vi_laws_row` ADD `start_comm_time` INT(11) NULL AFTER `publtime`;
ALTER TABLE `nv4_vi_laws_row` ADD `end_comm_time` INT(11) NULL AFTER `start_comm_time`;
ALTER TABLE `nv4_vi_laws_row` ADD `eid` INT(11) NULL DEFAULT '0' AFTER `sid`;
ALTER TABLE `nv4_vi_laws_row` ADD `approval` TINYINT(1) NOT NULL DEFAULT '0' AFTER `status`;//Trạng thái thông qua/chưa thông qua
```