TODO

```.gradle
buildscript {
    repositories {
        ...
        maven {
            name = 'nixium-repo'
            url = 'ci.nixium.com/plugin/repository/everything'
        }
        ...
    }

    dependencies {
        ...
        compile 'com.github.games647:scoreboardstats:0.9'
        ...
    }
}
```