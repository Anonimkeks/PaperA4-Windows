PAPER A4 1.2 — ПОРТ НА WINDOWS x64
30 ноября 2026

Это исходники порта найденного пользовательского PaperA4 для macOS 1.2.
Алгоритм PaperBack взят из этого проекта. Это не PunchCard.

СОСТАВ

src/core                 исходное C++-ядро PaperBack
src/engine.cpp           перенос оболочки файла и логики восстановления
src/window.cpp           русский интерфейс, предпросмотр и печать
src/platform/crypto_win.cpp  Windows CNG вместо CommonCrypto
upstream/macos-1.2        неизменённые исходники найденной macOS-версии
tests/fixtures           PDF оригинальной macOS-версии и многостраничный TIFF
vendor                   PDFium x64, исходники BZip2 и лицензии
Build-Windows.ps1        сборка, проверки и упаковка на Windows
.github/workflows        такой же процесс на Windows runner, если нужен CI
PROVENANCE.txt           происхождение и перечень изменений
VALIDATION.txt           результаты проверок и их ограничения

ЧТО СОХРАНЕНО

— блоки PaperBack 32×32, 90 байт полезных данных, CRC16, Reed–Solomon;
— исходное чередование данных и XOR-блоков, защита 1:5 / 1:10 / 1:15;
— оболочка PAPERA4.FILE.v1: имя UTF-8, длина, SHA-256, исходные байты;
— PDF A4 210×297 мм, поле кода с 12 мм, фиксированный шаг точек;
— режимы 50 / 100 / 200 / 300 / 360 / 450 data-dpi;
— сжатие BZip2 исходного формата PaperBack;
— восстановление PDF, PNG, BMP, JPEG, TIFF, многостраничных PDF/TIFF;
— исправление геометрии телефонных сканов из macOS-версии 1.2;
— импорт обычных PaperBack-файлов, включая LZMA2 и зашифрованные архивы.

PDFium нужен только для чтения PDF. Кодирование, распознавание блоков и
исправление ошибок выполняет исходное ядро проекта, без сторонних программ.
PDF создаётся потоково с однобитным растром без потерь: Flate,
BitsPerComponent 1, Interpolate false. Последняя страница не растягивается.

СБОРКА WINDOWS x64

Потребуются:
1. Windows 10 x64 (1809+) или Windows 11 x64.
2. Visual Studio 2022 либо Build Tools 2022: «Разработка классических
   приложений на C++», MSVC v143 x64 и Windows SDK.
3. CMake 3.24 или новее в PATH.
4. Qt 6.5+ для MSVC 2022 x64, включая Qt Image Formats (TIFF).
   Для воспроизведения проверки рекомендуем Qt 6.11.1 msvc2022_64.
   В исходной среде использовался Qt 6.11.1 для macOS arm64.

Официальные источники инструментов:
https://visualstudio.microsoft.com/visual-cpp-build-tools/
https://cmake.org/download/
https://www.qt.io/download-qt-installer-oss

Распакуйте исходники. В командной строке из папки проекта выполните:

  Build-Windows.cmd -QtRoot "C:\Qt\6.11.1\msvc2022_64"

Укажите фактический путь вашей установки Qt. Не выбирайте MinGW или ARM64.
Скрипт собирает Release x64, запускает проверки, копирует Qt и PDFium,
проверяет комплект после установки и создаёт:

  dist\PaperA4-Windows-x64.zip
  dist\PaperA4-Windows-x64\PaperA4.exe

Вся папка рядом с exe нужна для работы; один exe отдельно не переносите.
Для быстрой проверки вместо полного набора:

  Build-Windows.cmd -QtRoot "C:\Qt\6.11.1\msvc2022_64" -Quick

Сами исходники ядра, BZip2, XZ и PDFium входят в архив. Сборка не скачивает
дополнительные библиотеки. Установка Qt/Visual Studio выполняется заранее.

На другом компьютере установите официальный Microsoft Visual C++
Redistributable 2015–2022 x64, если его ещё нет:
https://aka.ms/vs/17/release/vc_redist.x64.exe
Скрипт не копирует отдельные библиотеки среды разработки MSVC в комплект.

РУЧНАЯ СБОРКА

  cmake -S . -B build-windows -G "Visual Studio 17 2022" -A x64 -DCMAKE_PREFIX_PATH="C:\Qt\6.11.1\msvc2022_64"
  cmake --build build-windows --config Release --parallel

Для запуска из build-windows\Release добавьте Qt\bin в PATH.
Для готовой переносимой папки используйте Build-Windows.cmd: он выполняет
windeployqt, добавляет TIFF, PDFium, лицензии и проверочные примеры.

ИСПОЛЬЗОВАНИЕ

Создать PDF: выберите файл, плотность и защиту, нажмите «Создать PDF».
Выбранный файл не преобразуется: фото, архив и программа сохраняют свои байты.
Печатайте на A4 в масштабе 100% / Actual size, без подгонки к странице.

Восстановить: переключите режим, выберите все сканы и нажмите
«Восстановить из сканов». Порядок страниц не важен. После успешной проверки
SHA-256 сохраните файл. Для обычного старого PaperBack показывается CRC16:
исходный SHA-256 в этом формате отсутствует.

При плотности 50 dpi начните с чтения PDF 150–300 dpi, для 100 — с 300 dpi.
Для 300 dpi — с 900–1200 dpi. PDF уже низкого качества не станет точнее от
увеличения параметра чтения. Телефонные сканы поддерживаются в пределах
геометрии, которую распознаёт оригинальное ядро 1.2.

Лимиты: исходный файл до 64 МиБ, до 1000 страниц. Имена с кириллицей
поддерживаются и в путях Windows. Недопустимые в Windows символы имени
старого macOS-файла заменяются при выборе имени результата; данные те же.

КОМАНДНАЯ СТРОКА

  PaperA4-cli.exe encode "file.bin" "print.pdf" --dpi 50 --recovery 10
  PaperA4-cli.exe encode "file.bin" "print.pdf" --dpi 300 --compress
  PaperA4-cli.exe decode "scan.pdf" --dpi 300 --output "restored.bin"
  PaperA4-cli.exe decode "page2.png" "page1.png" --output "restored.bin"
  PaperA4-cli.exe render "print.pdf" "pages" --dpi 300
  PaperA4-cli.exe pack "file.bin" "PaperA4.pba"
  PaperA4-cli.exe unpack "PaperA4.pba" "file.bin"

Результат восстановления сохраняется только после проверок целостности.
Ошибки возвращают ненулевой код. JSON в stdout содержит размер и SHA-256.

ПРОВЕРКИ

  papera4-core-tests.exe
  papera4-tests.exe --quick test-results
  papera4-tests.exe test-results

Полный набор проверяет все шесть плотностей, в том числе 500000 байт при
300 dpi и 1000000 байт при 450 dpi; пустые файлы, UTF-8, сжатие, сканы
в четырёх форматах, многостраничность, целостность и оригинальные macOS PDF.
Ожидаемый AES/PBKDF2-вектор получен от оригинального CommonCrypto; он
проверяет, что Windows BCrypt выдаёт совместимые зашифрованные байты.

СТАТУС ЭТОГО КОМПЛЕКТА

Порт скомпилирован и испытан на macOS arm64 из этих же C++ исходников.
Проверен обмен PDF с неизменённым движком macOS 1.2 в обе стороны.
Готовый Windows exe в этот исходный комплект не входит: Windows/ MSVC
в доступной среде отсутствовали. Скрипт сборки и Windows CNG-ветка здесь
не запускались на Windows. Точные результаты — в VALIDATION.txt.
Физическая печать, драйверы Windows и реальный сканер в этой работе
не проверялись. Проверьте восстановление пробного листа на своём оборудовании.

ЛИЦЕНЗИЯ И ИСТОЧНИКИ

GNU GPL v3, см. LICENSE.txt. Авторы исходного PaperBack: Oleh Yuschuk;
macOS port: Mike Buffington. Сведения из исходного проекта сохранены.
Дополнительные библиотеки и их лицензии перечислены в THIRD-PARTY.txt.
Документация Qt по сборке и развёртыванию:
https://doc.qt.io/qt-6/windows.html
https://doc.qt.io/qt-6/windows-deployment.html
