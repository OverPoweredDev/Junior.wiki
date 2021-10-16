I intend to make this a proper open-source project so the following sections are about developing and modifying the existing app. There's stuff from Navigation
to Contribution Guidelines so do check it out if you're helping out!

### Navigation

```
Junior/
├── assets/
│   └── banner.png
├── README.md
└── src/
    ├── android/..
    ├── build/..
    ├── assets/..
    ├── test/..
    ├── lib/
    │   ├── details_page/
    │   │   ├── body.dart
    │   │   └── components/..
    │   ├── homepage/
    │   │   ├── body.dart
    │   │   └── components/..
    │   ├── model
    │   │   └── novel.dart
    │   ├── main.dart
    │   └── theme.dart
    ├── pubspec.lock
    ├── pubspec.yaml
    └── src.iml
```

In case it's not obvious, `src/` contains all source files for the application, top-level `assets/` contains assets for the repo and README, `assets/` in `src/`
contains application data like the icon and all.

I've divided the application into subdirectories the way it makes sense to me. `main.dart` runs the entire thing, `theme.dart` contains constants for commonly
used colors, and more. The only model is `novel.dart`, which contains code for the Novel class, its attributes, and all methods involving reading and writing to
memory.

<br>

```
flutter_screen
├── body.dart/
└── components/
    ├── button.dart
    ├── list_tile.dart
    ├── searchbar.dart
    └── title.dart
```

A page looks something like above, with a body and a subdirectory of widget components. `body.dart` contains only top-level information on how to place the
widgets while the actual widgets will be in `components/`. Even if it's something as simple as a `Text()`, please make a separate class for it, it makes it
super easy to re-arrange stuff later on.

And that's about it for navigation! This is the layout that I feel is most intuitive and easy to work with tbh.

<br>

### Getting Started

To start working on this repository, just follow the below given steps and you are good to go :)

1. Fork this repository to your account by clicking the “Fork” button on top-right of the repository page.

   <img src="https://i.postimg.cc/3wn7mr1j/fork.png" alt="Fork" width="700">

2. Now, you will see copy a of the original repository in your account.

	<img src="https://i.postimg.cc/k5XPJ3C2/repo.png" alt="Repo" width="700">


3. Next, clone this repository to your machine with help of IDE or you can do it with command line as well. Use below command to clone it

		git clone https://github.com/<your-user-name>/Junior
	
	For Android Studio, you can clone it using "Get from Version Control" in VCS.
	
	<img src="https://i.postimg.cc/Kj4YR3yg/clone.png" alt="Android Studio" width="700">
	
	
4. Open this downloaded project in your IDE i.e. Android Studio, Visual Studio Code etc. 
    
 	 - For Android Studio go to Junior -> src -> lib -> main.dart and select "Enable Dart Support" option in top right corner.
   
 	 - Then, go to Junior -> src -> test -> pubspec.yaml and select "Get Dependencies" option.
   
	  - Now, open AVD Manager in android studio and run your virtual device.
   
 	 - Run the Project file and the application will get install on virtual device.
 	 
5. On App's home screen you will see various options like "Add New Novel", Setting, progress of ongoing novel and few other options. You are ready to Explore the app now :)
	
6. Create new branch and edit all the changes into it.

7. After changes completed, commit the changes and push it to github.

8. Now go to github repository and you will see the option "Compare and Create Pull Request". Click on it, review changes and create new Pull Request.

	<img src="https://i.postimg.cc/JnpNqqMw/pull.png" alt="Pull Request" width="700" >

<br>
