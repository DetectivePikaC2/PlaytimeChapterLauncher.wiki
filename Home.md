Welcome to the PlaytimeChapterLauncher wiki!

This will contain all the info you should need to incorporate this into your own fangame!

## Adding YOUR Logo

Once you have downloaded the project and imported it into godot, open the "chapter_select" scene.
It should look something like this:
<img width="2548" height="500" alt="image" src="https://github.com/user-attachments/assets/c2722d13-4878-420c-b25a-74442a54266c" />

In the "Logo" node, just add as a child whatever nodes you need to create your logo (ex. Sprite2D), or just modify the pre-existing "Label" node.

Now, when running the project your logo should be shown instead of "Your Logo Here".

### Adding YOUR Chapters

By default, the project has 4 chapters already in the launcher. These are just placeholders and can be removed by selecting the "ChapterSelect" node, then removing them from the exported array variable. To take their place, add your own item the array. The array uses a custom resource type called "ChapterData" and pretty much just lets you customize the chapter information such as the title and banner image. These options should be mostly self-explanatory.

<img width="255" height="44" alt="Screenshot 2025-09-07 005710" src="https://github.com/user-attachments/assets/cd6f94f6-bc17-4372-a5e9-8882f926549f" />

<img width="391" height="400" alt="Screenshot 2025-09-07 005723" src="https://github.com/user-attachments/assets/c0f10e57-9299-45da-a327-259a1987839d" />
