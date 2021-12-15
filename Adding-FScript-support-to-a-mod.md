### Note that this is indeded for developers that wish to use fscript and does not describe how to write/format the actuall script


### Description

FScript is essentially a String to Predicate parser, which comes packaged with a basic ui and some utility classes.

# Quick rundown

To get started, a Maven repo is available:
```
repositories {
	maven {
		url = 'https://maven.ssf.tf/'
	}
}
dependencies {
	modImplementation("tf.ssf.sfort:fscript:VERSION") {
		transitive = false
	}
}
```
just pass a String like so :
```
Default.SERVER_PLAYER_ENTITY.parse(STRING);
```
and use the returned Predicate where applicable (assuming the parser got a valid script)

# Slightly longer rundown
## Wanna add a scripting UI
```
client.setScreen(
new ScriptingScreen(
    new LiteralText("Scripting Screen"),
    null,                                            //if you want a screen to open when the scripting screen closes put it here
    new ScriptingScreen.Script(
       "MyScript",
       Default.SERVER_PLAYER_ENTITY,
       //all of the ones bellow can be null
       MyMod::save,
       MyMod::apply,
       MyMod::load
)));
```
## There's no default PredicateProvider for the class needed
make one!  
(and if it's a vanilla class please submit a issue / pr)  
(note that implementing Help is not required but highly recommended)
```
public class MyScript implements PredicateProvider<CLASS>, Help {
    @Override
    public Predicate<CLASS> getPredicate(String in, Set<String> dejavu){
        return switch (in){
            case "does_thing_happen" -> class::doesThingHappen;
            default -> null;
        };
    }

    @Override
    public Map<String, String> getHelp(){
        return help;
    }
    public final Map<String, String> help = new HashMap<>();
    public MyScript() {
        help.put("does_thing_happen", "Require thing to happen!");
    }
}
```
## dynamicly getting PredicateProviders
all the defaults can be found in this map `Default.getDefaultMap()`
## extending PredicateProviders
create a new PredicateProvider and run:
`PROVIDER.addProvider(EXTEND_PROVIDER);`

or either of these if you need higher/lower priority or an adapter  
`PROVIDER.addProvider(EXTEND_PROVIDER, 20);`  
`PROVIDER.addProvider(EXTEND_PROVIDER, provider -> eclass -> provider.test(eclass.extended_value))`

## extending Default PredicateProviders
should be done using the `fscript` entrypoint which loads when Default is loaded
```
public class InitFScript implements ModInitializer{
    @Override
    public void onInitialize(){
        Default.PROVIDER.addProvider();
    }
}
```
```
"entrypoints":{
   "fscript": ["InitFScript"]
}
```