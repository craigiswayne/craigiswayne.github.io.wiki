find which post templates are being used;

SELECT post.post_title 'Title', meta.meta_value as 'Template', post.guid as 'URL'
FROM wp_postmeta meta
LEFT JOIN wp_posts post ON meta.post_id = post.ID
WHERE meta.meta_key = "_wp_page_template"
AND post.post_title IS NOT NULL;
