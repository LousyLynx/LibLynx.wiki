# Getting Started
In this section, you will learn how to setup your environment, and get you ready to add blocks, and items!
### Table of contents
1. [Setting up your forge environment](https://github.com/LousyLynx/LibLynx/wiki/Getting-Started#user-content-setting-up-your-forge-environment)
2. [Adding the LibLynx dependency](https://github.com/LousyLynx/LibLynx/wiki/Getting-Started#user-content-adding-the-liblynx-dependency)
3. [Finishing up](https://github.com/LousyLynx/LibLynx/wiki/Getting-Started#user-content-finishing-up)

### Prerequisites
* There are no prerequisites for this section.

***

## Setting up your forge environment
Since I am too lazy to write out how to set up the forge environment, I will put a link [here](https://mcforge.readthedocs.io/en/latest/gettingstarted/). Just follow those steps, and you will be good to go.

***

## Adding the LibLynx dependency
To make LibLynx run with your mod, you must add it as a dependency. To do this, you must open up your `build.gradle` file. You must add this to it:

    repositories {
        maven {
            url "http://dl.bintray.com/lousylynx/dev"
        }
    }
There may already be a `repositories` section, so if there is, just add the maven part to it. Then, in your `dependencies` section, add this line:

    deobfCompile "liblynx:liblynx:0.1.+"
to make that section look like:

    dependencies {
        deobfCompile "liblynx:liblynx:0.1.+"
    }
Once you have that done, you are almost done. There is one last thing you must do. You must recompile Minecraft, and all of its' dependencies, for your IDE to realize the changes. Run these commands in this order:

    gradlew cleanCache
    gradlew setupDecompWorkspace --refresh-dependencies
Then, depending on which IDE you're using, run one of the following commands:
1. For Eclipse:

    gradlew eclipse
2. For Intellij Idea:

    gradlew genIntellijRuns
Once you have that done, you are finished with the dependencies.

***

## Finishing up
To finish up, you need to setup your main class, and related stuff. Start with your main class. Find your class that has the `@Mod` annotation. Add this to the parenthesis: `dependencies = "required-after:liblynx;"`, to make it look like this:

    @Mod(modid = "YOURMODIDHERE", version = "VERSIONHERE", dependencies = "required-after:liblynx;")
Once you have that, it is time to fix up your class. Make the class extend `ModBase`, to look like this:

    public class CLASSNAMEHERE extends ModBase {
Then you need to add your `preInit`, `init`, and `postInit` methods. Add them to make your main class look like this:

    @Mod(modid = "YOURMODIDHERE", version = "VERSIONHERE", dependencies = "required-after:liblynx;")
    public class CLASSNAMEHERE extends ModBase {
        @Override
        @EventHandler
        public void preInit(FMLPreInitializationEvent e) {
            
        }
    
        @Override
        @EventHandler
        public void init(FMLInitializationEvent e) {
            
        }

        @Override
        @EventHandler
        public void postInit(FMLPostInitializationEvent e) {
            
        }
    }
Once you've got that, you're done. You can now look at some other wiki pages, to learn how to do other things.