[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) / Undergraduate thesis  ·  [Türkçe](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/yasam-kocu.md) · **English**

# AI-Powered Life Coach

**Undergraduate thesis · Computer Engineering, Pamukkale University**

A short note or a photo is the starting point for music, film and book recommendations. Users can rate suggestions and return to past results, including those they generated as guests before signing up.

![Analysis screen with a sample journal entry and a photo selector](../gorseller/yasam-kocu/analiz.png)

*Users can start with a note, add a photo, or use a photo on its own.*

## From a journal entry to a playlist

The analysis service considers the wording of the note and, when provided, the facial expression in the photo. The web app and service share 12 mood categories. Results are grouped into music, films and books, with content from Spotify, TMDB and Google Books.

![Sample recommendations under the Happy category, with music, film and book tabs](../gorseller/yasam-kocu/oneriler.png)

*The screenshot uses demo data. Mood estimates are used for content recommendations only.*

## Who built what?

I built **eight React screens** and the **Flutter app**. The analysis, results, history and profile screens use the same services on web and mobile.

My teammate built the backend, including authentication, history and recommendations. Together we connected the clients to the .NET API and checked that a guest’s previous results remained available after registration.

## Test results

**42 of 42 web tests passed.** The 24 unit tests cover guest sessions, saved items and language settings, among other functions. The 18 interface tests include analysis, results and account screens. These counts cover the web client only.

**Technologies** · React, Vite, Flutter, Dart, Riverpod, .NET API, Vitest

[← All projects](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) · [Test details](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.en.md) · [Masora →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/masora.en.md)
