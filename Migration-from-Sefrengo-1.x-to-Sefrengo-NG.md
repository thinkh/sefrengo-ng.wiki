
# Breaking Changes
A list of breaking changes between Sefrengo 1.x and Sefrengo NG

## Database Model
* No support for table prefix (previous default `cms_`)
* Renamed `id<tablename>` to `id` (e.g., `cms_clients.idclient` to `clients.id`)
* Renamed `created` to `created_at` (Laravel default) in all tables
* Renamed `lastmodified` to `updated_at` (Laravel default) in all tables
* Renamed `author` to `created_from` and `updated_from` in all tables
