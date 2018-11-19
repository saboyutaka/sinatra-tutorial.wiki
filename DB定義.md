```sql
-- データベースを作成
CREATE DATABASE `tutorial` DEFAULT CHARACTER SET = `utf8mb4` DEFAULT COLLATE = `utf8mb4_bin`;

-- posts テーブルを作成
CREATE TABLE `posts`
(
  `id`         int(11) unsigned NOT NULL AUTO_INCREMENT,
  `title`      varchar(191) COLLATE utf8mb4_bin DEFAULT NULL,
  `image`      varchar(191) COLLATE utf8mb4_bin DEFAULT NULL,
  `created_at` datetime                         DEFAULT NULL,
  PRIMARY KEY (`id`)
);

-- postsにレコードをインサート
INSERT INTO `posts` (`id`, `title`, `image`, `created_at`) VALUES ('1', 'ねこ', 'neko.jpg', NOW());
INSERT INTO `posts` (`id`, `title`, `image`, `created_at`) VALUES ('2', '海', 'umi.jpg', NOW());
INSERT INTO `posts` (`id`, `title`, `image`, `created_at`) VALUES ('3', '空', 'sora.jpg', NOW());

-- 検索
SELECT * FROM `posts`;
```