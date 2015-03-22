# Enable JSHint checks

This makes sure you see the same JSHint warnings already in WebStorm that you would also see when running JSHint in the build.

File -> Settings

Languages & Frameworks -> JavaScript -> Code Quality Tools -> JSHint

![Configure WebStorm to use JSHint](https://cloud.githubusercontent.com/assets/3780183/6417574/813e9386-beae-11e4-8e22-2d917df01da1.png)

# Disable EditorConfig

EditorConfig is buggy in WebStorm 9 and causes problems with the code formatter. As we don't use it anyway, just disable it.

File -> Settings

![Disable EditorConfig](https://cloud.githubusercontent.com/assets/3780183/6417586/99d438e2-beae-11e4-8fd8-1312d17a08ab.PNG)