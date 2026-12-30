# Joining in

## A doll got something wrong

Open an issue with the exact sentence, what the doll did, and what you expected. The exact words matter: the dolls go by a grammar, and one “please” in an unlucky place can throw them. Leave out names and phone numbers of real people.

Want to fix it yourself? Put the sentence into `doll-app/engine/src/test/kotlin/dolls/BrainTest.kt` (Hindi goes into `HindiTest.kt`), watch the test fail, then teach `brain/Grammar.kt` or `brain/Hindi.kt` the new way of saying it.

## A new doll

1. **Body:** an entry in `doll-app/engine/src/main/kotlin/dolls/art/Cast.kt`. A doll is a list of shapes and a face. Copying one and changing numbers is a perfectly good start.
2. **Character:** walk, speed, hobbies and voice go into `motion/Soul.kt`.
3. **Opinions:** at least ten lines of its own in `talk/Lines.kt`.

Please bring somebody of your own invention. Characters from films, games and comics belong to other people.

## Before you send it

```sh
cd doll-app
gradle -p engine test
gradle -p preview test
```

Both run without Android tools and take a few minutes. GitHub runs them again, builds the app, and lets a robot use it on Android 8, 11, 15 and 16.

Whatever you contribute is published under the same [licence](LICENSE) as the rest.
