**Respaldo DLL**


-- actions definition

CREATE TABLE `actions` (`id` varchar(24) not null, `resource_id` varchar(24) null, `resource_type` varchar(50) not null, `actor_id` varchar(24) not null, `actor_type` varchar(50) not null, `event` varchar(50) not null, `context` text null, `created_at` datetime not null, primary key (`id`));


-- api_keys definition

CREATE TABLE `api_keys` (`id` varchar(24) not null, `type` varchar(50) not null, `secret` varchar(191) not null, `role_id` varchar(24) null, `integration_id` varchar(24) null, `user_id` varchar(24) null, `last_seen_at` datetime null, `last_seen_version` varchar(50) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `api_keys_secret_unique` on `api_keys` (`secret`);


-- benefits definition

CREATE TABLE `benefits` (`id` varchar(24) not null, `name` varchar(191) not null, `slug` varchar(191) not null, `created_at` datetime not null, `updated_at` datetime null, primary key (`id`));

CREATE UNIQUE INDEX `benefits_slug_unique` on `benefits` (`slug`);


-- brute definition

CREATE TABLE `brute` (`key` varchar(191) not null, `firstRequest` bigint not null, `lastRequest` bigint not null, `lifetime` bigint not null, `count` integer not null, primary key (`key`));


-- collections definition

CREATE TABLE `collections` (`id` varchar(24) not null, `title` varchar(191) not null, `slug` varchar(191) not null, `description` varchar(2000) null, `type` varchar(50) not null, `filter` text null, `feature_image` varchar(2000) null, `created_at` datetime not null, `updated_at` datetime null, primary key (`id`));

CREATE UNIQUE INDEX `collections_slug_unique` on `collections` (`slug`);


-- custom_theme_settings definition

CREATE TABLE `custom_theme_settings` (`id` varchar(24) not null, `theme` varchar(191) not null, `key` varchar(191) not null, `type` varchar(50) not null, `value` text null, primary key (`id`));


-- integrations definition

CREATE TABLE `integrations` (`id` varchar(24) not null, `type` varchar(50) not null default 'custom', `name` varchar(191) not null, `slug` varchar(191) not null, `icon_image` varchar(2000) null, `description` varchar(2000) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `integrations_slug_unique` on `integrations` (`slug`);


-- invites definition

CREATE TABLE `invites` (`id` varchar(24) not null, `role_id` varchar(24) not null, `status` varchar(50) not null default 'pending', `token` varchar(191) not null, `email` varchar(191) not null, `expires` bigint not null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `invites_token_unique` on `invites` (`token`);
CREATE UNIQUE INDEX `invites_email_unique` on `invites` (`email`);


-- jobs definition

CREATE TABLE `jobs` (`id` varchar(24) not null, `name` varchar(191) not null, `status` varchar(50) not null default 'queued', `started_at` datetime null, `finished_at` datetime null, `created_at` datetime not null, `updated_at` datetime null, primary key (`id`));

CREATE UNIQUE INDEX `jobs_name_unique` on `jobs` (`name`);


-- labels definition

CREATE TABLE `labels` (`id` varchar(24) not null, `name` varchar(191) not null, `slug` varchar(191) not null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `labels_name_unique` on `labels` (`name`);
CREATE UNIQUE INDEX `labels_slug_unique` on `labels` (`slug`);


-- members definition

CREATE TABLE `members` (`id` varchar(24) not null, `uuid` varchar(36) null, `email` varchar(191) not null, `status` varchar(50) not null default 'free', `name` varchar(191) null, `expertise` varchar(191) null, `note` varchar(2000) null, `geolocation` varchar(2000) null, `enable_comment_notifications` boolean not null default '1', `email_count` integer not null default '0', `email_opened_count` integer not null default '0', `email_open_rate` integer null, `email_disabled` boolean not null default '0', `last_seen_at` datetime null, `last_commented_at` datetime null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `members_uuid_unique` on `members` (`uuid`);
CREATE UNIQUE INDEX `members_email_unique` on `members` (`email`);
CREATE INDEX `members_email_open_rate_index` on `members` (`email_open_rate`);


-- mentions definition

CREATE TABLE `mentions` (`id` varchar(24) not null, `source` varchar(2000) not null, `source_title` varchar(2000) null, `source_site_title` varchar(2000) null, `source_excerpt` varchar(2000) null, `source_author` varchar(2000) null, `source_featured_image` varchar(2000) null, `source_favicon` varchar(2000) null, `target` varchar(2000) not null, `resource_id` varchar(24) null, `resource_type` varchar(50) null, `created_at` datetime not null, `payload` text null, `deleted` boolean not null default '0', `verified` boolean not null default '0', primary key (`id`));


-- migrations definition

CREATE TABLE "migrations" (`id` integer PRIMARY KEY AUTOINCREMENT NOT NULL, `name` varchar(120) NOT NULL, `version` varchar(70) NOT NULL, `currentVersion` varchar(255));

CREATE UNIQUE INDEX `migrations_name_version_unique` on `migrations` (`name`, `version`);


-- migrations_lock definition

CREATE TABLE `migrations_lock` (`lock_key` varchar(191) not null, `locked` boolean default '0', `acquired_at` datetime null, `released_at` datetime null, primary key (`lock_key`));


-- milestones definition

CREATE TABLE `milestones` (`id` varchar(24) not null, `type` varchar(24) not null, `value` integer not null, `currency` varchar(24) null, `created_at` datetime not null, `email_sent_at` datetime null, primary key (`id`));


-- mobiledoc_revisions definition

CREATE TABLE `mobiledoc_revisions` (`id` varchar(24) not null, `post_id` varchar(24) not null, `mobiledoc` text null, `created_at_ts` bigint not null, `created_at` datetime not null, primary key (`id`));

CREATE INDEX `mobiledoc_revisions_post_id_index` on `mobiledoc_revisions` (`post_id`);


-- newsletters definition

CREATE TABLE `newsletters` (`id` varchar(24) not null, `uuid` varchar(36) not null, `name` varchar(191) not null, `description` varchar(2000) null, `feedback_enabled` boolean not null default '0', `slug` varchar(191) not null, `sender_name` varchar(191) null, `sender_email` varchar(191) null, `sender_reply_to` varchar(191) not null default 'newsletter', `status` varchar(50) not null default 'active', `visibility` varchar(50) not null default 'members', `subscribe_on_signup` boolean not null default '1', `sort_order` integer not null default '0', `header_image` varchar(2000) null, `show_header_icon` boolean not null default '1', `show_header_title` boolean not null default '1', `title_font_category` varchar(191) not null default 'sans_serif', `title_alignment` varchar(191) not null default 'center', `show_feature_image` boolean not null default '1', `body_font_category` varchar(191) not null default 'sans_serif', `footer_content` text null, `show_badge` boolean not null default '1', `show_header_name` boolean not null default '1', `show_post_title_section` boolean not null default '1', `show_comment_cta` boolean not null default '1', `show_subscription_details` boolean not null default '0', `show_latest_posts` boolean not null default '0', `background_color` varchar(50) not null default 'light', `border_color` varchar(50) null, `title_color` varchar(50) null, `created_at` datetime not null, `updated_at` datetime null, primary key (`id`));

CREATE UNIQUE INDEX `newsletters_uuid_unique` on `newsletters` (`uuid`);
CREATE UNIQUE INDEX `newsletters_name_unique` on `newsletters` (`name`);
CREATE UNIQUE INDEX `newsletters_slug_unique` on `newsletters` (`slug`);


-- permissions definition

CREATE TABLE `permissions` (`id` varchar(24) not null, `name` varchar(50) not null, `object_type` varchar(50) not null, `action_type` varchar(50) not null, `object_id` varchar(24) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `permissions_name_unique` on `permissions` (`name`);


-- permissions_roles definition

CREATE TABLE `permissions_roles` (`id` varchar(24) not null, `role_id` varchar(24) not null, `permission_id` varchar(24) not null, primary key (`id`));


-- permissions_users definition

CREATE TABLE `permissions_users` (`id` varchar(24) not null, `user_id` varchar(24) not null, `permission_id` varchar(24) not null, primary key (`id`));


-- products definition

CREATE TABLE `products` (`id` varchar(24) not null, `name` varchar(191) not null, `slug` varchar(191) not null, `active` boolean not null default '1', `welcome_page_url` varchar(2000) null, `visibility` varchar(50) not null default 'none', `trial_days` integer not null default '0', `description` varchar(191) null, `type` varchar(50) not null default 'paid', `currency` varchar(50) null, `monthly_price` integer null, `yearly_price` integer null, `created_at` datetime not null, `updated_at` datetime null, `monthly_price_id` varchar(24) null, `yearly_price_id` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `products_slug_unique` on `products` (`slug`);


-- recommendations definition

CREATE TABLE `recommendations` (`id` varchar(24) not null, `url` varchar(2000) not null, `title` varchar(2000) not null, `excerpt` varchar(2000) null, `featured_image` varchar(2000) null, `favicon` varchar(2000) null, `description` varchar(2000) null, `one_click_subscribe` boolean not null default '0', `created_at` datetime not null, `updated_at` datetime null, primary key (`id`));


-- roles definition

CREATE TABLE `roles` (`id` varchar(24) not null, `name` varchar(50) not null, `description` varchar(2000) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `roles_name_unique` on `roles` (`name`);


-- roles_users definition

CREATE TABLE `roles_users` (`id` varchar(24) not null, `role_id` varchar(24) not null, `user_id` varchar(24) not null, primary key (`id`));


-- sessions definition

CREATE TABLE `sessions` (`id` varchar(24) not null, `session_id` varchar(32) not null, `user_id` varchar(24) not null, `session_data` varchar(2000) not null, `created_at` datetime not null, `updated_at` datetime null, primary key (`id`));

CREATE UNIQUE INDEX `sessions_session_id_unique` on `sessions` (`session_id`);


-- settings definition

CREATE TABLE `settings` (`id` varchar(24) not null, `group` varchar(50) not null default 'core', `key` varchar(50) not null, `value` text null, `type` varchar(50) not null, `flags` varchar(50) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `settings_key_unique` on `settings` (`key`);


-- snippets definition

CREATE TABLE `snippets` (`id` varchar(24) not null, `name` varchar(191) not null, `mobiledoc` text not null, `lexical` text null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `snippets_name_unique` on `snippets` (`name`);


-- tags definition

CREATE TABLE `tags` (`id` varchar(24) not null, `name` varchar(191) not null, `slug` varchar(191) not null, `description` text null, `feature_image` varchar(2000) null, `parent_id` varchar(191) null, `visibility` varchar(50) not null default 'public', `og_image` varchar(2000) null, `og_title` varchar(300) null, `og_description` varchar(500) null, `twitter_image` varchar(2000) null, `twitter_title` varchar(300) null, `twitter_description` varchar(500) null, `meta_title` varchar(2000) null, `meta_description` varchar(2000) null, `codeinjection_head` text null, `codeinjection_foot` text null, `canonical_url` varchar(2000) null, `accent_color` varchar(50) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `tags_slug_unique` on `tags` (`slug`);


-- temp_mail_events definition

CREATE TABLE `temp_mail_events` (`id` varchar(100) not null, `type` varchar(50) not null, `message_id` varchar(150) not null, `recipient` varchar(191) not null, `occurred_at` datetime not null, primary key (`id`));


-- tokens definition

CREATE TABLE `tokens` (`id` varchar(24) not null, `token` varchar(32) not null, `data` varchar(2000) null, `created_at` datetime not null, `updated_at` datetime null, `first_used_at` datetime null, `used_count` integer not null default '0', `created_by` varchar(24) not null, primary key (`id`));

CREATE INDEX `tokens_token_index` on `tokens` (`token`);


-- users definition

CREATE TABLE `users` (`id` varchar(24) not null, `name` varchar(191) not null, `slug` varchar(191) not null, `password` varchar(60) not null, `email` varchar(191) not null, `profile_image` varchar(2000) null, `cover_image` varchar(2000) null, `bio` text null, `website` varchar(2000) null, `location` text null, `facebook` varchar(2000) null, `twitter` varchar(2000) null, `accessibility` text null, `status` varchar(50) not null default 'active', `locale` varchar(6) null, `visibility` varchar(50) not null default 'public', `meta_title` varchar(2000) null, `meta_description` varchar(2000) null, `tour` text null, `last_seen` datetime null, `comment_notifications` boolean not null default '1', `free_member_signup_notification` boolean not null default '1', `paid_subscription_started_notification` boolean not null default '1', `paid_subscription_canceled_notification` boolean not null default '0', `mention_notifications` boolean not null default '1', `recommendation_notifications` boolean not null default '1', `milestone_notifications` boolean not null default '1', `donation_notifications` boolean not null default '1', `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, primary key (`id`));

CREATE UNIQUE INDEX `users_slug_unique` on `users` (`slug`);
CREATE UNIQUE INDEX `users_email_unique` on `users` (`email`);


-- donation_payment_events definition

CREATE TABLE `donation_payment_events` (`id` varchar(24) not null, `name` varchar(191) null, `email` varchar(191) not null, `member_id` varchar(24) null, `amount` integer not null, `currency` varchar(50) not null, `attribution_id` varchar(24) null, `attribution_type` varchar(50) null, `attribution_url` varchar(2000) null, `referrer_source` varchar(191) null, `referrer_medium` varchar(191) null, `referrer_url` varchar(2000) null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete SET NULL, primary key (`id`));


-- emails definition

CREATE TABLE `emails` (`id` varchar(24) not null, `post_id` varchar(24) not null, `uuid` varchar(36) not null, `status` varchar(50) not null default 'pending', `recipient_filter` text not null, `error` varchar(2000) null, `error_data` text null, `email_count` integer not null default '0', `delivered_count` integer not null default '0', `opened_count` integer not null default '0', `failed_count` integer not null default '0', `subject` varchar(300) null, `from` varchar(2000) null, `reply_to` varchar(2000) null, `html` text null, `plaintext` text null, `source` text null, `source_type` varchar(50) not null default 'html', `track_opens` boolean not null default '0', `track_clicks` boolean not null default '0', `feedback_enabled` boolean not null default '0', `submitted_at` datetime not null, `newsletter_id` varchar(24) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, foreign key(`newsletter_id`) references `newsletters`(`id`), primary key (`id`));

CREATE UNIQUE INDEX `emails_post_id_unique` on `emails` (`post_id`);
CREATE INDEX `emails_post_id_index` on `emails` (`post_id`);


-- members_cancel_events definition

CREATE TABLE `members_cancel_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `from_plan` varchar(255) not null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));


-- members_created_events definition

CREATE TABLE `members_created_events` (`id` varchar(24) not null, `created_at` datetime not null, `member_id` varchar(24) not null, `attribution_id` varchar(24) null, `attribution_type` varchar(50) null, `attribution_url` varchar(2000) null, `referrer_source` varchar(191) null, `referrer_medium` varchar(191) null, `referrer_url` varchar(2000) null, `source` varchar(50) not null, `batch_id` varchar(24) null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));


-- members_email_change_events definition

CREATE TABLE `members_email_change_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `to_email` varchar(191) not null, `from_email` varchar(191) not null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));


-- members_labels definition

CREATE TABLE `members_labels` (`id` varchar(24) not null, `member_id` varchar(24) not null, `label_id` varchar(24) not null, `sort_order` integer not null default '0', foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`label_id`) references `labels`(`id`) on delete CASCADE, primary key (`id`));


-- members_login_events definition

CREATE TABLE `members_login_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));


-- members_newsletters definition

CREATE TABLE `members_newsletters` (`id` varchar(24) not null, `member_id` varchar(24) not null, `newsletter_id` varchar(24) not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`newsletter_id`) references `newsletters`(`id`) on delete CASCADE, primary key (`id`));


-- members_paid_subscription_events definition

CREATE TABLE `members_paid_subscription_events` (`id` varchar(24) not null, `type` varchar(50) null, `member_id` varchar(24) not null, `subscription_id` varchar(24) null, `from_plan` varchar(255) null, `to_plan` varchar(255) null, `currency` varchar(191) not null, `source` varchar(50) not null, `mrr_delta` integer not null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));


-- members_payment_events definition

CREATE TABLE `members_payment_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `amount` integer not null, `currency` varchar(191) not null, `source` varchar(50) not null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));


-- members_product_events definition

CREATE TABLE `members_product_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `product_id` varchar(24) not null, `action` varchar(50) null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`product_id`) references `products`(`id`), primary key (`id`));


-- members_products definition

CREATE TABLE `members_products` (`id` varchar(24) not null, `member_id` varchar(24) not null, `product_id` varchar(24) not null, `sort_order` integer not null default '0', `expiry_at` datetime null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`product_id`) references `products`(`id`) on delete CASCADE, primary key (`id`));


-- members_status_events definition

CREATE TABLE `members_status_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `from_status` varchar(50) null, `to_status` varchar(50) null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));


-- members_stripe_customers definition

CREATE TABLE `members_stripe_customers` (`id` varchar(24) not null, `member_id` varchar(24) not null, `customer_id` varchar(255) not null, `name` varchar(191) null, `email` varchar(191) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));

CREATE UNIQUE INDEX `members_stripe_customers_customer_id_unique` on `members_stripe_customers` (`customer_id`);


-- members_subscribe_events definition

CREATE TABLE `members_subscribe_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `subscribed` boolean not null default '1', `created_at` datetime not null, `source` varchar(50) null, `newsletter_id` varchar(24) null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`newsletter_id`) references `newsletters`(`id`), primary key (`id`));


-- offers definition

CREATE TABLE `offers` (`id` varchar(24) not null, `active` boolean not null default '1', `name` varchar(191) not null, `code` varchar(191) not null, `product_id` varchar(24) not null, `stripe_coupon_id` varchar(255) null, `interval` varchar(50) not null, `currency` varchar(50) null, `discount_type` varchar(50) not null, `discount_amount` integer not null, `duration` varchar(50) not null, `duration_in_months` integer null, `portal_title` varchar(191) null, `portal_description` varchar(2000) null, `created_at` datetime not null, `updated_at` datetime null, foreign key(`product_id`) references `products`(`id`), primary key (`id`));

CREATE UNIQUE INDEX `offers_name_unique` on `offers` (`name`);
CREATE UNIQUE INDEX `offers_code_unique` on `offers` (`code`);
CREATE UNIQUE INDEX `offers_stripe_coupon_id_unique` on `offers` (`stripe_coupon_id`);


-- post_revisions definition

CREATE TABLE `post_revisions` (`id` varchar(24) not null, `post_id` varchar(24) not null, `lexical` text null, `created_at_ts` bigint not null, `created_at` datetime not null, `author_id` varchar(24) null, `title` varchar(2000) null, `post_status` varchar(50) null, `reason` varchar(50) null, `feature_image` varchar(2000) null, `feature_image_alt` varchar(191) null, `feature_image_caption` text null, constraint `post_revs_author_id_foreign` foreign key(`author_id`) references `users`(`id`), primary key (`id`));

CREATE INDEX `post_revisions_post_id_index` on `post_revisions` (`post_id`);


-- posts definition

CREATE TABLE `posts` (`id` varchar(24) not null, `uuid` varchar(36) not null, `title` varchar(2000) not null, `slug` varchar(191) not null, `mobiledoc` text null, `lexical` text null, `html` text null, `comment_id` varchar(50) null, `plaintext` text null, `feature_image` varchar(2000) null, `featured` boolean not null default '0', `type` varchar(50) not null default 'post', `status` varchar(50) not null default 'draft', `locale` varchar(6) null, `visibility` varchar(50) not null default 'public', `email_recipient_filter` text not null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, `published_at` datetime null, `published_by` varchar(24) null, `custom_excerpt` varchar(2000) null, `codeinjection_head` text null, `codeinjection_foot` text null, `custom_template` varchar(100) null, `canonical_url` text null, `newsletter_id` varchar(24) null, `show_title_and_feature_image` boolean not null default '1', foreign key(`newsletter_id`) references `newsletters`(`id`), primary key (`id`));

CREATE INDEX `posts_published_at_index` on `posts` (`published_at`);
CREATE UNIQUE INDEX `posts_slug_type_unique` on `posts` (`slug`, `type`);


-- posts_authors definition

CREATE TABLE `posts_authors` (`id` varchar(24) not null, `post_id` varchar(24) not null, `author_id` varchar(24) not null, `sort_order` integer not null default '0', foreign key(`post_id`) references `posts`(`id`), foreign key(`author_id`) references `users`(`id`), primary key (`id`));


-- posts_meta definition

CREATE TABLE `posts_meta` (`id` varchar(24) not null, `post_id` varchar(24) not null, `og_image` varchar(2000) null, `og_title` varchar(300) null, `og_description` varchar(500) null, `twitter_image` varchar(2000) null, `twitter_title` varchar(300) null, `twitter_description` varchar(500) null, `meta_title` varchar(2000) null, `meta_description` varchar(2000) null, `email_subject` varchar(300) null, `frontmatter` text null, `feature_image_alt` varchar(191) null, `feature_image_caption` text null, `email_only` boolean not null default '0', foreign key(`post_id`) references `posts`(`id`), primary key (`id`));

CREATE UNIQUE INDEX `posts_meta_post_id_unique` on `posts_meta` (`post_id`);


-- posts_products definition

CREATE TABLE `posts_products` (`id` varchar(24) not null, `post_id` varchar(24) not null, `product_id` varchar(24) not null, `sort_order` integer not null default '0', foreign key(`post_id`) references `posts`(`id`) on delete CASCADE, foreign key(`product_id`) references `products`(`id`) on delete CASCADE, primary key (`id`));


-- posts_tags definition

CREATE TABLE `posts_tags` (`id` varchar(24) not null, `post_id` varchar(24) not null, `tag_id` varchar(24) not null, `sort_order` integer not null default '0', foreign key(`post_id`) references `posts`(`id`), foreign key(`tag_id`) references `tags`(`id`), primary key (`id`));


-- products_benefits definition

CREATE TABLE `products_benefits` (`id` varchar(24) not null, `product_id` varchar(24) not null, `benefit_id` varchar(24) not null, `sort_order` integer not null default '0', foreign key(`product_id`) references `products`(`id`) on delete CASCADE, foreign key(`benefit_id`) references `benefits`(`id`) on delete CASCADE, primary key (`id`));


-- recommendation_click_events definition

CREATE TABLE `recommendation_click_events` (`id` varchar(24) not null, `recommendation_id` varchar(24) not null, `member_id` varchar(24) null, `created_at` datetime not null, foreign key(`recommendation_id`) references `recommendations`(`id`) on delete CASCADE, foreign key(`member_id`) references `members`(`id`) on delete SET NULL, primary key (`id`));


-- recommendation_subscribe_events definition

CREATE TABLE `recommendation_subscribe_events` (`id` varchar(24) not null, `recommendation_id` varchar(24) not null, `member_id` varchar(24) null, `created_at` datetime not null, foreign key(`recommendation_id`) references `recommendations`(`id`) on delete CASCADE, foreign key(`member_id`) references `members`(`id`) on delete SET NULL, primary key (`id`));


-- redirects definition

CREATE TABLE `redirects` (`id` varchar(24) not null, `from` varchar(2000) not null, `to` varchar(2000) not null, `post_id` varchar(24) null, `created_at` datetime not null, `updated_at` datetime null, foreign key(`post_id`) references `posts`(`id`) on delete SET NULL, primary key (`id`));


-- stripe_products definition

CREATE TABLE `stripe_products` (`id` varchar(24) not null, `product_id` varchar(24) null, `stripe_product_id` varchar(255) not null, `created_at` datetime not null, `updated_at` datetime null, foreign key(`product_id`) references `products`(`id`), primary key (`id`));

CREATE UNIQUE INDEX `stripe_products_stripe_product_id_unique` on `stripe_products` (`stripe_product_id`);


-- subscriptions definition

CREATE TABLE `subscriptions` (`id` varchar(24) not null, `type` varchar(50) not null, `status` varchar(50) not null, `member_id` varchar(24) not null, `tier_id` varchar(24) not null, `cadence` varchar(50) null, `currency` varchar(50) null, `amount` integer null, `payment_provider` varchar(50) null, `payment_subscription_url` varchar(2000) null, `payment_user_url` varchar(2000) null, `offer_id` varchar(24) null, `expires_at` datetime null, `created_at` datetime not null, `updated_at` datetime null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`tier_id`) references `products`(`id`), foreign key(`offer_id`) references `offers`(`id`), primary key (`id`));


-- suppressions definition

CREATE TABLE `suppressions` (`id` varchar(24) not null, `email` varchar(191) not null, `email_id` varchar(24) null, `reason` varchar(50) not null, `created_at` datetime not null, foreign key(`email_id`) references `emails`(`id`), primary key (`id`));

CREATE UNIQUE INDEX `suppressions_email_unique` on `suppressions` (`email`);


-- webhooks definition

CREATE TABLE `webhooks` (`id` varchar(24) not null, `event` varchar(50) not null, `target_url` varchar(2000) not null, `name` varchar(191) null, `secret` varchar(191) null, `api_version` varchar(50) not null default 'v2', `integration_id` varchar(24) not null, `last_triggered_at` datetime null, `last_triggered_status` varchar(50) null, `last_triggered_error` varchar(50) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, foreign key(`integration_id`) references `integrations`(`id`) on delete CASCADE, primary key (`id`));


-- collections_posts definition

CREATE TABLE `collections_posts` (`id` varchar(24) not null, `collection_id` varchar(24) not null, `post_id` varchar(24) not null, `sort_order` integer not null default '0', foreign key(`collection_id`) references `collections`(`id`) on delete CASCADE, foreign key(`post_id`) references `posts`(`id`) on delete CASCADE, primary key (`id`));


-- comments definition

CREATE TABLE `comments` (`id` varchar(24) not null, `post_id` varchar(24) not null, `member_id` varchar(24) null, `parent_id` varchar(24) null, `status` varchar(50) not null default 'published', `html` text null, `edited_at` datetime null, `created_at` datetime not null, `updated_at` datetime not null, foreign key(`post_id`) references `posts`(`id`) on delete CASCADE, foreign key(`member_id`) references `members`(`id`) on delete SET NULL, foreign key(`parent_id`) references `comments`(`id`) on delete CASCADE, primary key (`id`));


-- email_batches definition

CREATE TABLE `email_batches` (`id` varchar(24) not null, `email_id` varchar(24) not null, `provider_id` varchar(255) null, `status` varchar(50) not null default 'pending', `member_segment` text null, `error_status_code` integer null, `error_message` varchar(2000) null, `error_data` text null, `created_at` datetime not null, `updated_at` datetime not null, foreign key(`email_id`) references `emails`(`id`), primary key (`id`));


-- email_recipients definition

CREATE TABLE `email_recipients` (`id` varchar(24) not null, `email_id` varchar(24) not null, `member_id` varchar(24) not null, `batch_id` varchar(24) not null, `processed_at` datetime null, `delivered_at` datetime null, `opened_at` datetime null, `failed_at` datetime null, `member_uuid` varchar(36) not null, `member_email` varchar(191) not null, `member_name` varchar(191) null, foreign key(`email_id`) references `emails`(`id`), foreign key(`batch_id`) references `email_batches`(`id`), primary key (`id`));

CREATE INDEX `email_recipients_member_id_index` on `email_recipients` (`member_id`);
CREATE INDEX `email_recipients_delivered_at_index` on `email_recipients` (`delivered_at`);
CREATE INDEX `email_recipients_opened_at_index` on `email_recipients` (`opened_at`);
CREATE INDEX `email_recipients_failed_at_index` on `email_recipients` (`failed_at`);
CREATE INDEX `email_recipients_email_id_member_email_index` on `email_recipients` (`email_id`, `member_email`);


-- email_spam_complaint_events definition

CREATE TABLE `email_spam_complaint_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `email_id` varchar(24) not null, `email_address` varchar(191) not null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`email_id`) references `emails`(`id`), primary key (`id`));

CREATE UNIQUE INDEX `email_spam_complaint_events_email_id_member_id_unique` on `email_spam_complaint_events` (`email_id`, `member_id`);


-- members_click_events definition

CREATE TABLE `members_click_events` (`id` varchar(24) not null, `member_id` varchar(24) not null, `redirect_id` varchar(24) not null, `created_at` datetime not null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`redirect_id`) references `redirects`(`id`) on delete CASCADE, primary key (`id`));


-- members_feedback definition

CREATE TABLE `members_feedback` (`id` varchar(24) not null, `score` integer not null default '0', `member_id` varchar(24) not null, `post_id` varchar(24) not null, `created_at` datetime not null, `updated_at` datetime null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`post_id`) references `posts`(`id`) on delete CASCADE, primary key (`id`));


-- members_stripe_customers_subscriptions definition

CREATE TABLE `members_stripe_customers_subscriptions` (`id` varchar(24) not null, `customer_id` varchar(255) not null, `ghost_subscription_id` varchar(24) null, `subscription_id` varchar(255) not null, `stripe_price_id` varchar(255) not null default '', `status` varchar(50) not null, `cancel_at_period_end` boolean not null default '0', `cancellation_reason` varchar(500) null, `current_period_end` datetime not null, `start_date` datetime not null, `default_payment_card_last4` varchar(4) null, `created_at` datetime not null, `created_by` varchar(24) not null, `updated_at` datetime null, `updated_by` varchar(24) null, `mrr` integer not null default '0', `offer_id` varchar(24) null, `trial_start_at` datetime null, `trial_end_at` datetime null, `plan_id` varchar(255) not null, `plan_nickname` varchar(50) not null, `plan_interval` varchar(50) not null, `plan_amount` integer not null, `plan_currency` varchar(191) not null, foreign key(`customer_id`) references `members_stripe_customers`(`customer_id`) on delete CASCADE, constraint `mscs_ghost_subscription_id_foreign` foreign key(`ghost_subscription_id`) references `subscriptions`(`id`) on delete CASCADE, foreign key(`offer_id`) references `offers`(`id`), primary key (`id`));

CREATE UNIQUE INDEX `members_stripe_customers_subscriptions_subscription_id_unique` on `members_stripe_customers_subscriptions` (`subscription_id`);
CREATE INDEX `members_stripe_customers_subscriptions_stripe_price_id_index` on `members_stripe_customers_subscriptions` (`stripe_price_id`);


-- members_subscription_created_events definition

CREATE TABLE `members_subscription_created_events` (`id` varchar(24) not null, `created_at` datetime not null, `member_id` varchar(24) not null, `subscription_id` varchar(24) not null, `attribution_id` varchar(24) null, `attribution_type` varchar(50) null, `attribution_url` varchar(2000) null, `referrer_source` varchar(191) null, `referrer_medium` varchar(191) null, `referrer_url` varchar(2000) null, `batch_id` varchar(24) null, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`subscription_id`) references `members_stripe_customers_subscriptions`(`id`) on delete CASCADE, primary key (`id`));


-- offer_redemptions definition

CREATE TABLE `offer_redemptions` (`id` varchar(24) not null, `offer_id` varchar(24) not null, `member_id` varchar(24) not null, `subscription_id` varchar(24) not null, `created_at` datetime not null, foreign key(`offer_id`) references `offers`(`id`) on delete CASCADE, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, foreign key(`subscription_id`) references `members_stripe_customers_subscriptions`(`id`) on delete CASCADE, primary key (`id`));


-- stripe_prices definition

CREATE TABLE `stripe_prices` (`id` varchar(24) not null, `stripe_price_id` varchar(255) not null, `stripe_product_id` varchar(255) not null, `active` boolean not null, `nickname` varchar(50) null, `currency` varchar(191) not null, `amount` integer not null, `type` varchar(50) not null default 'recurring', `interval` varchar(50) null, `description` varchar(191) null, `created_at` datetime not null, `updated_at` datetime null, foreign key(`stripe_product_id`) references `stripe_products`(`stripe_product_id`), primary key (`id`));

CREATE UNIQUE INDEX `stripe_prices_stripe_price_id_unique` on `stripe_prices` (`stripe_price_id`);


-- comment_likes definition

CREATE TABLE `comment_likes` (`id` varchar(24) not null, `comment_id` varchar(24) not null, `member_id` varchar(24) not null, `created_at` datetime not null, `updated_at` datetime not null, foreign key(`comment_id`) references `comments`(`id`) on delete CASCADE, foreign key(`member_id`) references `members`(`id`) on delete CASCADE, primary key (`id`));


-- comment_reports definition

CREATE TABLE `comment_reports` (`id` varchar(24) not null, `comment_id` varchar(24) not null, `member_id` varchar(24) null, `created_at` datetime not null, `updated_at` datetime not null, foreign key(`comment_id`) references `comments`(`id`) on delete CASCADE, foreign key(`member_id`) references `members`(`id`) on delete SET NULL, primary key (`id`));


-- email_recipient_failures definition

CREATE TABLE `email_recipient_failures` (`id` varchar(24) not null, `email_id` varchar(24) not null, `member_id` varchar(24) null, `email_recipient_id` varchar(24) not null, `code` integer not null, `enhanced_code` varchar(50) null, `message` varchar(2000) not null, `severity` varchar(50) not null default 'permanent', `failed_at` datetime not null, `event_id` varchar(255) null, foreign key(`email_id`) references `emails`(`id`), foreign key(`email_recipient_id`) references `email_recipients`(`id`), primary key (`id`));
