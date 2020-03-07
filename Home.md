`$args_sf = array(
    'post_type' => 'post',
    'posts_per_page' => -1,
    'category_name'=>'le-saviez-vous',
    'suppress_filters' => 0
);
$loop = new wp_Query($args_sf);
while($loop->have_posts()) : $loop->the_post(); ?>
<a href="<?= get_permalink(); ?>" class="grid-item block block-simple block-did-u-know">
    <div class="img-block">
        <?= get_the_post_thumbnail($post->ID, 'category-thumb'); ?>
    </div>
    <div class="link-card"><?= the_title(); ?></div>
</a>
<?php 
endwhile;
wp_reset_query();`