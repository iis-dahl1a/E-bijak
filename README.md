<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## E-BIJAK di GitHub Pages

Folder [docs](docs/) berisi versi statis E-BIJAK yang siap dipublikasikan. Buka [docs/index.html](docs/index.html) untuk mencobanya. Profil, jawaban, dan progres tersimpan lewat `localStorage` di browser. Versi ini bisa dijalankan langsung tanpa PHP atau database.

1. Buat repositori **public** kosong bernama `e-bijak` di GitHub. Saat membuatnya, biarkan README, .gitignore, dan lisensi kosong.
2. Buka PowerShell di folder proyek ini dan jalankan perintah berikut. Ganti `USERNAME` dengan username GitHub kamu.

   ```powershell
   git init -b main
   git add -- docs/ README.md
   git commit -m "Publish E-BIJAK ke GitHub Pages"
   git remote add origin https://github.com/USERNAME/e-bijak.git
   git push -u origin main
   ```

3. Buka repositori di GitHub. Masuk ke **Settings → Pages**. Pada **Source**, pilih **Deploy from a branch**. Pilih branch **main** dan folder **/docs**, lalu klik **Save**. [Panduan GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
4. Setelah deploy selesai, klik **Visit site** di **Settings → Pages**. Alamatnya berbentuk `https://USERNAME.github.io/e-bijak/`.

Untuk memperbarui situs, edit isi `docs/`, lalu jalankan `git add -- docs/`, `git commit -m "Update E-BIJAK"`, dan `git push`. Versi statis ini dibuat dari demo offline di `demo/index.html`. Perubahan pada kode Laravel perlu diterapkan juga ke versi statis jika ingin tampil di GitHub Pages.

Progres mengikuti browser, profil browser, dan alamat situs yang sama. Saat pertama kali membuka versi GitHub Pages, mulai dengan progres baru karena data dari localhost atau file lokal tersimpan di alamat yang berbeda.

## E-BIJAK Bab 1

Use chapter-specific scene compositions and fresh mascot poses for every new chapter. Keep character identities, use transparent mascot assets, and use dedicated placeholders while artwork is pending. Landing and Peta Petualangan art can guide style only.

Run `php artisan migrate` against the configured E-BIJAK MariaDB database and `npm run build` to build the app. Start from the existing landing page, enter a student name and class, then choose **Amati & Prediksi** on the Adventure Map. Progress resumes within the same student session. The Bab 2 placeholder reads the original prediction from that session's Bab 1 record.

Use [config/chapter1.php](config/chapter1.php) to update the draft reading, cover, prediction input and choices, mascot dialogue, fluency examples, glossary, and matching content. Set `prediction.allow_text` and provide keyed `prediction.choices` for the modes the client approves. Set `draft` to `false` when the reading has been approved.

1. Put the approved MP4 in `public/assets/chapter-1/video/pemantik.mp4`. Set `video.source` to `assets/chapter-1/video/pemantik.mp4`. Set `video.captions` to the public-relative path of the Indonesian WebVTT file when available. Keep or update `video.poster`. Without a configured file, the scene shows the illustrated poster and keeps the video completion field empty.
2. Put the narration under `public/assets/chapter-1/audio/` and set `reading.audio` to its public-relative path. In `reading.paragraphs`, mark syllable boundaries with `|`, preserve punctuation, and include explicit spaces between words. Set `reading.timings` by zero-based `paragraph.segment.syllable` with `[startSeconds, endSeconds]` for each spoken syllable. For example, `'0.0.0' => [0.32, 0.47]` highlights the first syllable in the first segment of the first paragraph during that interval. Use nonoverlapping intervals measured against the approved recording at normal speed. Both playback speeds use the same track times.
3. Add public-relative `audio` paths to dialogue lines, glossary entries, and fluency examples when their recordings are approved. Update portrait and cover paths when the approved artwork arrives. Each character can also provide expression artwork as `poses.<expression>.portrait`. If Laravel configuration is cached, run `php artisan config:clear` or rebuild the config cache after the update.

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework. You can also check out [Laravel Learn](https://laravel.com/learn), where you will be guided through building a modern Laravel application.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the [Laravel Partners program](https://partners.laravel.com).

### Premium Partners

- **[Vehikl](https://vehikl.com)**
- **[Tighten Co.](https://tighten.co)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel)**
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Redberry](https://redberry.international/laravel-development)**
- **[Active Logic](https://activelogic.com)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
