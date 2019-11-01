Bind the Rootstrap Tabs Manager within a Hybrid\Tools\ServiceProvider class. 

Example Provider:

```
<?php
use Hybrid\Tools\ServiceProvider;
use Rootstrap\Rootstrap;
use Rootstrap\Tabs\Manager as RootstrapTabs;

/**
 * Rootstrap service provider.
 *
 * @since  1.0.0
 * @access public
 */
class RootstrapProvider extends ServiceProvider {

    /**
     * Register classes and bind to the container
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function register() {

        /**
         * Rootstrap Core
         */
        $this->app->singleton( 'rootstrap', 
            new Rootstrap() 
        );

        /**
         * Rootstrap Tabs
         */
        $this->app->singleton( 'rootstrap/tabs',
            new RootstrapTabs()
        );             
    }

    /**
     * Boot Modules
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function boot() {
        $this->app->resolve('rootstrap')->boot();
        $this->app->resolve('rootstrap/tabs')->boot();
    }
}

```
The Tabs functionality will then be available in customize_register. 
