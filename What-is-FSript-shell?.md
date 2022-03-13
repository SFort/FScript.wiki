Fscript shell is a version of fscript that doesn't do anything, since it removes all the minecraft dependencies removed.

The idea behind it being if you want FScript integration and are willing todo without the `ScriptingScreen` helper class

this can be called even from versions of minecraft that FScript dosn't support

eliviating the worry of fscript holding you back as a dev dependency

```
repositories {
	maven {
		url = 'https://maven.ssf.tf/'
	}
}
dependencies {
	modImplementation("tf.ssf.sfort:fscript-shell:VERSION")
}
```