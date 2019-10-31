The Tabs module allows you to create a tabbed interface within sections in the customizer control panel. 
There is also the option to add a preview device trigger when opening a tab. 


To create a new tab group:

```
/* Define our sections and controls */

$wp_customize->add_section( 'my_section', array(
    'title' => esc_html__( 'My Section', 'theme' ),
    'panel' => 'my_panel'
));

    $wp_customize->add_setting( 'my_section_setting', array(
        'sanitize_callback' => 'sanitize_text_field',
        'transport' => 'postMessage',
    ));

    $wp_customize->add_control( 'my_section_setting', array(
        'label' => esc_html__( 'My Setting Label', 'theme' ),
        'section' => 'my_section',
        'type' => 'text',
    ));

$wp_customize->add_section( 'my_other_section', array(
    'title' => esc_html__( 'My Other Section', 'theme' ),
    'panel' => 'my_panel'
));

    $wp_customize->add_setting( 'my_other_section_setting', array(
        'sanitize_callback' => 'sanitize_text_field',
        'transport' => 'postMessage',
    ));

    $wp_customize->add_control( 'my_other_section_setting', array(
        'label' => esc_html__( 'My Other Setting Label', 'theme' ),
        'section' => 'my_other_section',
        'type' => 'text',
    ));

/* Create the tabs */

tabs( $wp_customize, [
    'title' => esc_html__( 'My Tabs Title', 'taproot' ),
    'panel' => 'my_panel',
    'tabs' => [
        'my_section' => [
            'label' => 'Tab 1',
            'device' => 'desktop'
        ],
        'my_other_section' => [
            'label' => 'Tab 2',
            'device' => 'tablet'
        ],				
    ],
]);

```
The key for each tab in the tabs array is the section id that you want to be in the tab group. The first tab defined in the tabs array will be visible in the panel, while the proceeding tabs will be hidden until opening the tab. 

The 'title' value will show at the top of the customizer panel for all tabs. If not defined, the title of the first tab section will be used.

The tabs 'label' is the text that displays inside the tab. There's limited space for tabs, so keep this brief.

The 'device' assigned will activate the device preview when the tab is clicked to open. This is optional. Tabs that are bound to a device will show the device icon in the title section of the customizer control panel. 

If not defining a device, you can pass in the label value instead of an array, like so:

```
tabs( $wp_customize, [
    'title' => esc_html__( 'My Tabs Title', 'taproot' ),
    'panel' => 'my_panel',
    'tabs' => [
        'my_section' => 'Tab 1',
        'my_other_section' => 'Tab 2'
    ],
]);

```

