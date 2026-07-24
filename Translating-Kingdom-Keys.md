# Translating Kingdom Keys

If you'd like to help translate Kingdom Keys into another language this guide will show you how you can do so.

First of all you'll need an Github account.

Then you'll need to fork the repository, shown below.
![Fork button](https://i.postimg.cc/RvJdyrm0/68747470733a2f2f692e696d6775722e636f6d2f6b7752724961502e706e67.png)

Once you've done that go to your forked version of the repository and navigate to /src/main/resources/assets/kingdomkeys/lang/
![Lang folder](https://i.postimg.cc/rpCChL7C/68747470733a2f2f692e696d6775722e636f6d2f636f6d304c43442e706e67.png)

If the language file already exists you can edit the file if you want to improve it but please do not change the en_us file or the en_gb file

Click 'Create new file' and name it "xx_xx.json" where "xx_xx" is the locale code (in-game) [which you can find here](http://minecraft.gamepedia.com/Language)
So if you wanted to translate the mod into French you would name the file "fr_fr.json" (for real!)

Now to translate the mod, copy everything from "en_us.json" which can be found [here](https://raw.githubusercontent.com/Wehavecookies56/Kingdom-Keys/master/src/generated/resources/assets/kingdomkeys/lang/en_us.json)
It should look something like this
![Language file](https://i.postimg.cc/tgttrH8B/68747470733a2f2f692e696d6775722e636f6d2f35705176744a662e706e67.png)

Now this is where you can translate everything

So for example if you wanted to translate Fire magic into Japanese you would do this

en_us: "magic.magic_fire0.name": "Fire",

ja_jp: "magic.magic_fire0.name": "ファイア",

Once you've completed the file go down to the bottom of the page and click the green button that says "Commit new file"

Now you just need to create a pull request

![Create pull request](https://i.postimg.cc/fbjjHh1C/68747470733a2f2f692e696d6775722e636f6d2f727769753543682e706e67.png)

Then just click the green button which says "Open pull request"

Once you've done this we'll just need to accept the pull request and merge it.

## Updating the translation

As we update the mod we are likely to add various translation keys for any new items, blocks, guis, etc. if you want the translation to work correctly after an update I would suggest comparing the updated en_us.json for any new keys to add to your language file and create a pull request to update it with the new translations.
In the future I want to move all the language files over to data generation so it will be easier to find what needs to be translated.
