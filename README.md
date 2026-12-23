[![MatchApp Ai, MEMORUNA and ReelForge by Jonas Junior](github-profile-banner.jpg)](https://matchapp.tv/founder/)

# Jonas Junior

**Founder & software engineer · Adv_Dev_Ops · Rio de Janeiro, Brazil**

One evening my partner and I spent so long reading film descriptions that we barely had time left to watch a movie. I built [MatchApp Ai](https://matchapp.tv/) to answer the question we kept asking each other. *What are we both in the mood for tonight?*

I work independently, from the first sketch through the Google Play release. My background in search and digital marketing still shapes how I build software. I start with the words people use when they want something but can't quite name it.

[Try Match Together](https://matchapp.tv/together.html) · [Read the code tour](https://github.com/jonasdesouzajr-maker/matchapp.tv/blob/main/README.md) · [Guia em português](https://github.com/jonasdesouzajr-maker/matchapp.tv/blob/main/docs/match-together.pt-BR.md)

## From my studio

| Project | What you can do | Try it |
| --- | --- | --- |
| <img src="studio/matchapp.png" width="44" alt=""><br>**MatchApp Ai** | Pick a mood and a streaming service, or bring two sets of preferences together for one film. | [Web](https://matchapp.tv/) · [Android](https://play.google.com/store/apps/details?id=com.jonas.papercup) |
| <img src="studio/memoruna.webp" width="44" alt=""><br>**MEMORUNA** | Turn over two cards, remember the animals and find the pairs. Choose a calm round or play against the clock. | [Google Play](https://play.google.com/store/apps/details?id=com.jonas.luminamatch) |
| **MatchApp Ai KIDS** | Safe, parent-controlled movie and series discovery for kids, with Lumi. No ads. | Closed testing |
| <img src="studio/reelforge.jpg" width="44" alt=""><br>**ReelForge: Cinema Clash** | Step onto a film set in a 3D Godot game. Face waves of shadow critics and the boss at the end of each chapter. | [Google Play](https://play.google.com/store/apps/details?id=com.reelforge.cinemaclash) |

## How does a shared pick work?

In the classic flow, each person gets a veto. [The session resolver](https://github.com/jonasdesouzajr-maker/matchapp.tv/blob/main/together.js) filters the catalog for everyone in the room before it asks the AI to rank any titles.

One edge case is a race between two sessions. If both pick the same film and only one can reserve it, what should the other screen show? [The test for that race](https://github.com/jonasdesouzajr-maker/matchapp.tv/blob/main/tests/together-matching-reliability-20261018.test.cjs) runs with local data.

## Inside the projects

- [**matchapp.tv**](https://github.com/jonasdesouzajr-maker/matchapp.tv) brings together the browser experience, regional viewing guides and automated checks for the site.
- [**MatchApp Ai companion**](https://github.com/jonasdesouzajr-maker/matchapp-ai) pairs a React and TypeScript interface with a local Python companion.
- [**MEMORUNA content**](https://github.com/jonasdesouzajr-maker/memoruna-content) distributes signed game content separately from Android releases.

## Connect

[My story](https://matchapp.tv/founder/) · [Feedback](https://matchapp.tv/contact.html) · [LinkedIn](https://www.linkedin.com/in/jonasnjr) · [@jonasambrosi](https://www.instagram.com/jonasambrosi) · [@matchapp.tv](https://www.instagram.com/matchapp.tv) · [matchapp.tv](https://matchapp.tv/)
