## users
Laravel authentication table.

## member_profiles
Additional member information.

Fields:
- user_id
- display_name
- bio
- avatar_path
- account_type
- status

## images
Main stock image records.

Fields:
- title
- slug
- description
- image_preview_path
- image_file_path
- thumbnail_path
- price
- license_type
- visibility_status
- approval_status
- uploaded_by_user_id

## image_categories
Examples:
- Lifestyle
- Beach
- Resort
- Nature
- Wellness
- Community

## image_tags
Searchable image tags.

## image_category
Pivot table connecting images and categories.

## image_tag
Pivot table connecting images and tags.

## image_collections
Examples:
- Featured
- Summer Lifestyle
- Resort Living
- Professional Editorial

## image_collection_items
Connects images to collections.

## orders
Fields:
- user_id
- order_number
- subtotal
- tax
- total
- payment_status
- order_status

## order_items
Fields:
- order_id
- image_id
- price
- license_type

## downloads
Fields:
- user_id
- image_id
- order_item_id
- downloaded_at
- ip_address

## blog_posts
Fields:
- title
- slug
- excerpt
- body
- featured_image_path
- status
- published_at
- author_user_id

## blog_categories
Blog organization categories.

## blog_post_category
Pivot table connecting blog posts and categories.

## comments
Fields:
- user_id
- blog_post_id
- body
- status
- approved_at

## site_pages
Editable content pages:
- About
- Terms
- Privacy
- Licensing

## site_settings
Fields:
- key
- value
- type
- group

## themes (Optional)
Fields:
- name
- label
- description
- settings_json
- is_active
