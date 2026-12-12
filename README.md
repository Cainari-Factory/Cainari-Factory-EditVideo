# EditVideo

**EditVideo** is an offline mobile video editor for Android by **Cainari Factory**.  
The app runs 100% locally on your device: no watermarks, no required registration, and no hidden uploads of your videos to third-party servers.

## Key Features
- **Editing & Merging:** trim, split, and combine multiple video clips (MP4, MOV, MKV, WebM) into a single project.
- **Layers & Overlays:** add text, images, subtitles, and background audio tracks.
- **Effects & Color:** filters, color adjustments, clip transitions, masks, and keyframe animations.
- **Transformations:** speed control, reverse playback, mirroring, and cropping.
- **Local Export:** save finished videos, audio tracks, and still frames directly to your phone's storage.

## Privacy
All processing and rendering operations are performed locally on the user's device. The app requests access to media files and storage solely to open source files and save exported results. See `PRIVACY_POLICY.md` for details.

## Building the Project
The project is configured for automated builds via **GitHub Actions** — every update to the `main` branch automatically builds signed release **APK** (for direct installation) and **AAB** (for Google Play publishing) files and publishes them in the **Releases** section.

Local build with Gradle:
```bash
./gradlew assembleRelease
./gradlew bundleRelease
```

## Support the Project (Voluntary)
The app is free, and all features are available right away with no restrictions. If you would like to voluntarily support the development of **EditVideo**:

- **Purpose:** Voluntary developer support (MDL)
- **IBAN:** `MD37VI022520100012543MDL`
- **Recipient:** `CONSTANTIN ISTRATII`
- **Bank:** `BC "Victoriabank" S.A.`
- **SWIFT:** `VICBMD2X`

## Community & Feedback
- **Discord:** [https://discord.gg/8RvHEBgu](https://discord.gg/8RvHEBgu)
- **Repository:** [https://github.com/Cainari-Factory/Cainari-Factory-EditVideo](https://github.com/Cainari-Factory/Cainari-Factory-EditVideo)
- **Report a Bug:** [Issues](https://github.com/Cainari-Factory/Cainari-Factory-EditVideo/issues) tab

## License
This project is distributed under the **MIT License** (see the `LICENSE` file for details).  
Copyright © 2026 Constantin Istratii (Cainari Factory).  
Based on open-source code licensed under the MIT License (Copyright © 2024 Tharun Birla).
