> **Personal project:** Translations may not be perfect yet — corrections are welcome via an issue. It was made solely as a personal project.

> **Built with AI assistance:** This project was designed and directed by me, with code generated and reviewed with the help of AI tools. I test and approve every release before publishing it.

Build ready-to-import NoLook spoiler filters for films, series, games, anime, books, music and events.

[Open NoLook Filter Studio](https://sandwichpower.github.io/nolook-filter-studio/)

![NoLook Filter Studio](docs/images/filter-studio.png)

NoLook Filter Studio helps you create a `.nolook` filter without typing every keyword by hand. Search for a title, review the suggested franchise terms, characters, actors and phrases, then export a filter that can be imported into NoLook.

You can adjust the protection level, language packs and every generated list before downloading the finished file.

## How to open NoLook Filter Studio

### Online (recommended)

Open [https://sandwichpower.github.io/nolook-filter-studio/](https://sandwichpower.github.io/nolook-filter-studio/) in your browser. No account, download or installation is required.

### Offline

Download [`NoLook_Filter_Studio.html`](NoLook_Filter_Studio.html) from this repository and open it with a modern web browser.

## Features

### Build keyword and spoiler lists

Each filter contains three kinds of words:

- **Keywords** always count as a match.
- **Spoiler words** only count when the post also mentions one of your keywords or a related topic.
- **Topic words** provide context for spoiler words, but don't hide anything by themselves.

This makes it possible to catch vague spoiler posts without blocking every unrelated use of words such as "ending" or "leak".

### Recognise media titles

Search across public media databases and choose the correct result when several works share the same title. The app can use the selected work's metadata to suggest related terms and people.

### Review before exporting

Inspect and fine-tune the franchise terms, characters, actors, phrases and final NoLook lists before generating the file. Manual additions are kept when the filter is regenerated.

### Pick up where you left off

Your current draft is saved automatically in your browser, with Undo and Redo while you work. Exported `.nolook` files download directly to your device.

## Importing a `.nolook` file into NoLook

1. On the NoLook home screen, click the QR code icon in the top-right corner.

   ![Open the QR code screen from the NoLook home screen](docs/images/import-step-1.png)

2. Click **Import blocks** and select the `.nolook` file created with NoLook Filter Studio.

   ![Import blocks in NoLook](docs/images/import-step-2.png)

3. The filter created with NoLook Filter Studio will now appear among your blocks.

   ![Imported block in NoLook](docs/images/import-step-3.png)

## Platforms

| Platform | Support |
| --- | --- |
| Windows | Open the HTML file in a modern browser |
| macOS | Open the HTML file in a modern browser |
| Linux | Open the HTML file in a modern browser |
| Android | Open the HTML file in a modern browser |

No installation or build step is required.

## Download

Download [`NoLook_Filter_Studio.html`](NoLook_Filter_Studio.html) and open it in your browser.

## Privacy

NoLook Filter Studio doesn't require an account. Your current draft and interface preferences stay in your browser; exported filters stay on your device unless you share them yourself.

Title searches may contact public metadata providers to identify the work and retrieve related terms.

## Building from source

NoLook Filter Studio is distributed as a single self-contained HTML file.

### Project structure

| File | Contents |
| --- | --- |
| `NoLook_Filter_Studio.html` | Complete application |
| `docs/images/` | Repository images |

## Version history

See the [Releases page](https://github.com/SandwichPower/nolook-filter-studio/releases) for the changelog of each version.

## License

This is an unofficial community tool and is not affiliated with NoLook.

NoLook was created by [ItsZedK](https://github.com/ItsZedK/NoLook).

## Support

Found a bug or have a suggestion? Open an issue in this repository.
