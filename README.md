<div align="center">

# ISO Forge

### Create bootable USB media from ISO and IMG on macOS

A native SwiftUI utility for Windows UEFI installers and hybrid Linux images, with whole-drive and existing-partition workflows.

**Latest app version: 1.2.6**

[Українська версія нижче](#українська)

</div>

---

## Features

- **Windows UEFI:** prepares a FAT32 installer drive and copies files with SHA-256 verification.
- **Large Windows images:** splits oversized `.wim` files into FAT32-compatible `.swm` parts; converts a large `sources/install.esd` before splitting.
- **Linux and other systems:** writes supported hybrid ISO/IMG images directly to a whole drive or, with a bootability caveat, to a selected partition.
- **Partition mode:** formats only the selected existing partition and checks that the partition map and neighboring partitions remain unchanged.
- **Safety checks:** identifies external physical drives, protects system/source volumes, checks capacity, requires a typed target confirmation, supports cancellation, and verifies written files. A verified temporary copy of the selected ISO/IMG is removed after success, failure, or cancellation.
- **Bilingual interface:** Ukrainian, English, or automatic selection from the macOS preferred language.

## Requirements

- macOS 14 or later
- Xcode Command Line Tools or Xcode for building
- An ISO/IMG image and an external drive with enough space

## Install or build

Download the app from the repository’s **Releases** page, or build it locally:

```bash
git clone https://github.com/Matey-prog/ISOForge.git
cd ISOForge
bash scripts/build-app.sh
```

The app bundle is created at `dist/ISO Forge.app`. To install it into `/Applications`:

```bash
bash scripts/build-app.sh --install
```

The build fetches and bundles wimlib; Homebrew is not required. Review the included licenses and provenance files under `Vendor/wimlib` before redistributing a build.

## Use

1. Choose an ISO or IMG.
2. Select **Whole USB** to prepare an entire external drive, or **Existing partition** to preserve the rest of that drive.
3. Review the target and confirm its identifier before formatting.
4. Wait for the write and SHA-256 verification to finish.

The language menu in the top-right lets you choose **System language**, **Українська**, or **English**. System language follows the macOS preferred language: Ukrainian for Ukrainian, English for every other language.

### If macOS blocks the app

If Gatekeeper says the app cannot be opened because it is not from an identified developer, first make sure you downloaded it from this project's trusted GitHub **Releases** page. Then:

1. Try to open **ISO Forge.app** once and dismiss the warning.
2. Open **System Settings → Privacy & Security**.
3. Scroll to the **Security** section and click **Open Anyway** next to the ISO Forge message. Authenticate if macOS asks.
4. Open the app again and confirm **Open** in the prompt.

The **Open Anyway** option appears after macOS has blocked the app. If it is missing, try opening the app once more and return to Privacy & Security. Do not bypass Gatekeeper for an app whose source you cannot verify.

### Allow USB access

If ISO Forge reports **Operation not permitted** while opening a USB drive for writing, grant it Full Disk Access:

1. Open **System Settings → Privacy & Security → Full Disk Access**.
2. Click **+**, select **ISO Forge.app** (usually in `/Applications`), and enable its switch. Authenticate if prompted.
3. Quit and reopen ISO Forge, then retry the write.

macOS requires this permission for ISO Forge to access physical USB devices directly.

> **Warning:** Formatting erases all data on the selected target. In whole-drive mode, all partitions on that drive are erased. In partition mode, only the selected partition is formatted.

> **Bootability:** Windows UEFI installers are prepared as FAT32. Firmware compatibility can vary. Directly writing a hybrid ISO to a partition does not guarantee that the computer firmware can boot it; whole-drive writing is usually the appropriate mode for hybrid images.

## Development

```bash
swift build --disable-sandbox --scratch-path "$HOME/Library/Caches/ua.isoforge/swift-build"
```

Core and disposable-image tests are in `Tests/`. They do not validate physical USB bootability. Never use valuable or system storage as a test target.

## License

ISO Forge is licensed under the **GNU General Public License v3.0 only**. The full license text is in [`LICENSE`](LICENSE).

Bundled third-party components retain their own licenses and notices. See `Vendor/*/PROVENANCE.txt` and the corresponding license files before modifying or redistributing a build. Source and license notices for the bundled wimlib build are included in `Vendor/wimlib`.

---

<a id="українська"></a>

## Українська

ISO Forge — нативна програма для macOS, що створює завантажувальні USB-накопичувачі з ISO та IMG. Підтримує інсталяційні образи Windows UEFI, гібридні образи Linux, запис на весь зовнішній диск або на окремий наявний розділ.

**Актуальна версія програми: 1.2.6**

### Можливості

- **Windows UEFI:** підготовка FAT32 та копіювання файлів із перевіркою SHA-256.
- **Великі образи Windows:** поділ великих `.wim` на частини `.swm`, сумісні з FAT32; великий `sources/install.esd` перед поділом перетворюється.
- **Linux та інші системи:** побайтовий запис підтримуваних гібридних ISO/IMG на цілий диск або окремий розділ. Для розділу завантаження не гарантується.
- **Режим окремого розділу:** форматується лише вибраний розділ; програма перевіряє, що таблиця розділів і сусідні розділи не змінилися.
- **Захисні перевірки:** визначення зовнішніх фізичних дисків, захист системних дисків і вихідного ISO, перевірка обсягу, підтвердження ідентифікатора цілі, зупинка операції та перевірка записаних файлів. Перевірена тимчасова копія ISO/IMG видаляється після успішного завершення, помилки або скасування.
- **Дві мови:** українська, англійська або автоматичний вибір за мовою macOS.

### Вимоги

- macOS 14 або новіша
- Xcode Command Line Tools або Xcode для збирання
- ISO/IMG та зовнішній накопичувач достатнього обсягу

### Збирання та встановлення

```bash
git clone https://github.com/Matey-prog/ISOForge.git
cd ISOForge
bash scripts/build-app.sh
```

Застосунок буде створено в `dist/ISO Forge.app`. Для встановлення в `/Applications` виконайте:

```bash
bash scripts/build-app.sh --install
```

Під час збирання завантажується та додається wimlib; Homebrew не потрібен. Перед поширенням перегляньте ліцензії та відомості про походження компонентів у `Vendor/wimlib`.

### Використання

1. Виберіть ISO або IMG.
2. Оберіть **Увесь USB**, щоб підготувати весь зовнішній диск, або **Окремий розділ**, щоб зберегти решту розділів.
3. Перевірте ціль і підтвердьте її ідентифікатор перед форматуванням.
4. Дочекайтеся завершення запису та перевірки SHA-256.

Меню мови у правому верхньому куті пропонує **Мова системи**, **Українська** та **English**. Автоматичний режим використовує українську, якщо основна мова macOS — українська; для будь-якої іншої мови вмикається англійська.

### Якщо macOS блокує програму

Якщо Gatekeeper повідомляє, що програму не можна відкрити, бо її розробника не вдалося ідентифікувати, спершу переконайтеся, що завантажили її з довіреної сторінки **Releases** цього GitHub-проєкту. Потім:

1. Спробуйте відкрити **ISO Forge.app** і закрийте попередження.
2. Відкрийте **Системні параметри → Конфіденційність і безпека**.
3. Прокрутіть до розділу **Безпека** й натисніть **Відкрити все одно** біля повідомлення про ISO Forge. За запитом підтвердьте дію.
4. Відкрийте програму ще раз і натисніть **Відкрити** у діалоговому вікні.

Кнопка **Відкрити все одно** з’являється після того, як macOS заблокувала програму. Якщо її немає, спробуйте відкрити програму ще раз і знову перевірте розділ «Конфіденційність і безпека». Не обходьте Gatekeeper для програми, походження якої ви не можете перевірити.

### Надати доступ до USB

Якщо під час відкриття USB для запису ISO Forge показує **Operation not permitted**, надай програмі повний доступ до диска:

1. Відкрий **Системні параметри → Конфіденційність і безпека → Повний доступ до диска**.
2. Натисни **+**, вибери **ISO Forge.app** (зазвичай у `/Applications`) і ввімкни перемикач. Якщо система попросить — підтвердь дію.
3. Закрий і знову відкрий ISO Forge, тоді повтори запис.

Цей дозвіл потрібен macOS, щоб ISO Forge могла напряму працювати з фізичними USB-пристроями.

> **Увага:** форматування стирає дані вибраної цілі. У режимі всього диска стираються всі його розділи. У режимі окремого розділу форматується лише він.

> **Завантаження:** Windows UEFI готується у FAT32. Сумісність залежить від прошивки. Побайтовий запис гібридного ISO у розділ не гарантує завантаження; для таких образів зазвичай слід обирати запис на весь диск.

### Розробка

```bash
swift build --disable-sandbox --scratch-path "$HOME/Library/Caches/ua.isoforge/swift-build"
```

Тести ядра та роботи з тимчасовими образами розміщено в `Tests/`. Вони не підтверджують завантаження з фізичного USB. Не використовуйте системні диски або накопичувачі з важливими даними для тестів.

### Ліцензія

ISO Forge поширюється за умовами **GNU General Public License версії 3.0 (лише цієї версії)**. Повний текст ліцензії наведено у файлі [`LICENSE`](LICENSE).

Вбудовані компоненти зберігають власні ліцензії та повідомлення про авторські права. Перед зміною або поширенням збірки перегляньте `Vendor/*/PROVENANCE.txt` і відповідні файли ліцензій. Вихідний код та повідомлення про ліцензію вбудованої збірки wimlib містяться в `Vendor/wimlib`.
