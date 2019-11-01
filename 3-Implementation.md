The Rootstrap Tabs module allows you to create a tabbed interface within sections in the customizer control panel. 

## Create a Tab Group

There are two different ways to create tabs. In order for the tabs to be created successfully, the panels and sections need to have already been created within 'customize_register' when defining the tabs. To ensure that this has already happened, there is a filter available that fires after the Rootstrap hooks for adding panels and sections. 

To create a new tab group using the filter:

```
add_filter('rootstrap/tabs', function($tabs){
    
    // Add a new tabs group
    $tabs[] = [

        // The tabs group title
        'title' => __('My Tabs Title', 'my-project'),

        // An array of sections to be added to the tabs group
        'sections' => [

            // the section id
            'my-section' => [ 

                // the text that displays in the tab
                'label' => __('Tab 1', 'my-project'),

                // should the section be hidden in the panel?
                'hide' => false 
            ],

            // the section id
            'my-other-section' => [

                // the text that displays in the tab 
                'label' => __('Tab 2', 'my-project'), 

                // should the section be hidden in the panel?
                'hide' => true 
            ],
        ]
    ];

    return $tabs;
});

```
If you'd prefer to create the panel, sections, controls and tabs all in one place rather than using the filter, you can also create a new tabs group with the Rootstrap\Tabs\Tabs class directly:

```
use Rootstrap\Tabs\Tabs;
use WP_Customize_Preview;

// Inside a customize_register callback,
// after creating panels, sections, controls, etc
$my_tabs = new Tabs( WP_Customize_Preview $manager, [

    // The tabs group title
    'title' => __('My Tabs Title', 'my-project'),

    // An array of sections to be added to the tabs group
    'sections' => [

        // the section id
        'my-section' => [ 

            // the text that displays in the tab
            'label' => __('Tab 1', 'my-project'),

            // should the section be hidden in the panel?
            'hide' => false 
        ],

        // the section id
        'my-other-section' => [

            // the text that displays in the tab 
            'label' => __('Tab 2', 'my-project'), 

            // should the section be hidden in the panel?
            'hide' => true 
        ],
    ]
]);
```
## Parameters

The 'title' value will show at the top of the customizer panel for all tabs. If not defined, the title of the first tab section will be used.

The 'sections' parameter is an array of customizer sections to add to the tab group. The key for each section is the section id that you want to add to the tab group. 

Each section's 'label' is the text that displays inside the tab. There's limited space for tabs, so keep this brief.

A section's 'hide' parameter determines whether it will be visible in the panel. Set 'hide' to false to hide the section unless opened from the tabs interface. 




