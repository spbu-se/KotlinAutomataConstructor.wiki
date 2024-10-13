## Ссылки для скачивания
<details>
<summary>Windows</summary> 

  * [Скачать для 64-bit](https://github.com/spbu-se/KotlinAutomataConstructor/releases/download/v1.3.0-SNAPSHOT/automaton-constructor-1.3.0-SNAPSHOT-win-64-bit.zip)
    * Установщик автоматически установит зависимости (альтернативно можно запустить предустановленную версию из jar-архива)
  * [Скачать для 32-bit](https://github.com/spbu-se/KotlinAutomataConstructor/releases/download/v1.3.0-SNAPSHOT/automaton-constructor-1.3.0-SNAPSHOT-win-32-bit.jar)
    * Дополнительно требуется хотя бы Java 11, можно скачать установщик [здесь](https://www.azul.com/downloads/?version=java-17-lts&os=windows&architecture=x86-32-bit&package=jdk#zulu) (выберите `.msi` установщик)

</details>

<details>
<summary>Linux</summary> 

  * [Скачать для x64](https://github.com/spbu-se/KotlinAutomataConstructor/releases/download/v1.3.0-SNAPSHOT/automaton-constructor-1.3.0-SNAPSHOT-linux-x64.zip)
    * Дополнительно требуется хотя бы Java 11, можно установить командой `sudo apt-get install openjdk-17-jre`
  * [Скачать для ARM64](https://github.com/spbu-se/KotlinAutomataConstructor/releases/download/v1.3.0-SNAPSHOT/automaton-constructor-1.3.0-SNAPSHOT-linux-arm64.zip)
    * Дополнительно требуется хотя бы Java 11, можно установить командой `sudo apt-get install openjdk-17-jre`

</details>

<details>
<summary>macOS</summary> 

  * [Скачать для x64](https://github.com/spbu-se/KotlinAutomataConstructor/releases/download/v1.3.0-SNAPSHOT/automaton-constructor-1.3.0-SNAPSHOT-macos-x64.jar)
    * Дополнительно требуется хотя бы Java 11, можно скачать установщик [здесь](https://download.oracle.com/java/17/latest/jdk-17_macos-x64_bin.dmg)
  * [Скачать для ARM64](https://github.com/spbu-se/KotlinAutomataConstructor/releases/download/v1.3.0-SNAPSHOT/automaton-constructor-1.3.0-SNAPSHOT-macos-arm64.jar)
    * Дополнительно требуется хотя бы Java 11, можно скачать установщик [здесь](https://download.oracle.com/java/17/latest/jdk-17_macos-aarch64_bin.dmg)

</details>

## Содержание

  * [Быстрый старт](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%91%D1%8B%D1%81%D1%82%D1%80%D1%8B%D0%B9-%D1%81%D1%82%D0%B0%D1%80%D1%82)
    * [Установка](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%91%D1%8B%D1%81%D1%82%D1%80%D1%8B%D0%B9-%D1%81%D1%82%D0%B0%D1%80%D1%82#%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0)
    * [Создание вычислителя](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%91%D1%8B%D1%81%D1%82%D1%80%D1%8B%D0%B9-%D1%81%D1%82%D0%B0%D1%80%D1%82#%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B2%D1%8B%D1%87%D0%B8%D1%81%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D1%8F)
    * [Редактирование вычислителя](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%91%D1%8B%D1%81%D1%82%D1%80%D1%8B%D0%B9-%D1%81%D1%82%D0%B0%D1%80%D1%82#%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B2%D1%8B%D1%87%D0%B8%D1%81%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D1%8F)
    * [Отладка](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%91%D1%8B%D1%81%D1%82%D1%80%D1%8B%D0%B9-%D1%81%D1%82%D0%B0%D1%80%D1%82#%D0%BE%D1%82%D0%BB%D0%B0%D0%B4%D0%BA%D0%B0)
    * [Преобразования](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%91%D1%8B%D1%81%D1%82%D1%80%D1%8B%D0%B9-%D1%81%D1%82%D0%B0%D1%80%D1%82#%D0%BF%D1%80%D0%B5%D0%BE%D0%B1%D1%80%D0%B0%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F)
    * [Библиотека готовых вычислителей](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%91%D1%8B%D1%81%D1%82%D1%80%D1%8B%D0%B9-%D1%81%D1%82%D0%B0%D1%80%D1%82#%D0%B1%D0%B8%D0%B1%D0%BB%D0%B8%D0%BE%D1%82%D0%B5%D0%BA%D0%B0-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D0%B2%D1%8B%D1%87%D0%B8%D1%81%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D0%B5%D0%B9)
  * [Визуальный редактор](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%92%D0%B8%D0%B7%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%BE%D1%80)
  * [Табличные представления](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%A2%D0%B0%D0%B1%D0%BB%D0%B8%D1%87%D0%BD%D1%8B%D0%B5-%D0%BF%D1%80%D0%B5%D0%B4%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F)
  * [Исполнение и отладка](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D1%82%D0%BB%D0%B0%D0%B4%D0%BA%D0%B0)
    * [Ввод входных данных](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D1%82%D0%BB%D0%B0%D0%B4%D0%BA%D0%B0#%D0%B2%D0%B2%D0%BE%D0%B4-%D0%B2%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D1%85-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
    * [Мгновенное исполнение](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D1%82%D0%BB%D0%B0%D0%B4%D0%BA%D0%B0#%D0%BC%D0%B3%D0%BD%D0%BE%D0%B2%D0%B5%D0%BD%D0%BD%D0%BE%D0%B5-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5)
    * [Отладка](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D1%82%D0%BB%D0%B0%D0%B4%D0%BA%D0%B0#%D0%BE%D1%82%D0%BB%D0%B0%D0%B4%D0%BA%D0%B0)
    * [Запуск через тестовую панель](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D1%82%D0%BB%D0%B0%D0%B4%D0%BA%D0%B0#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-%D1%82%D0%B5%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E-%D0%BF%D0%B0%D0%BD%D0%B5%D0%BB%D1%8C)
  * [Поддерживаемые типы вычислителей](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B8%D0%B2%D0%B0%D0%B5%D0%BC%D1%8B%D0%B5-%D1%82%D0%B8%D0%BF%D1%8B-%D0%B2%D1%8B%D1%87%D0%B8%D1%81%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D0%B5%D0%B9)
  * [Преобразования и алгоритмы](https://github.com/spbu-se/KotlinAutomataConstructor/wiki/%D0%9F%D1%80%D0%B5%D0%BE%D0%B1%D1%80%D0%B0%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%B8-%D0%B0%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC%D1%8B)
