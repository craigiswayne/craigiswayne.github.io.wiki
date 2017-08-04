```php
\Kirki::add_config( 'my_theme', array(
    'capability'    => 'edit_theme_options',
    'option_type'   => 'theme_mod',
) );


\Kirki::add_panel( 'my_panel', array(
    'priority'    => 10,
    'title'       => __( 'My Panel', 'textdomain' ),
    'description' => __( 'My Description', 'textdomain' ),
) );

\Kirki::add_section( 'my_section', array(
    'title'          => __( 'My Section' ),
    'description'    => __( 'Add custom CSS here' ),
    'panel'          => 'my_panel', // Not typically needed.
    'priority'       => 160,
    'capability'     => 'edit_theme_options',
    'theme_supports' => '', // Rarely needed.
) );

\Kirki::add_field( 'my_theme', array(
    'settings' => 'my_setting',
    'label'    => __( 'My custom control', 'translation_domain' ),
    'section'  => 'my_section',
    'type'     => 'text',
    'priority' => 10,
    'default'  => 'some-default-value',
) );
```