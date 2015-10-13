> **This is primary concept, it can be changed or outdated in later development.**
> Generally it's a brefly explenation of mockups, key-features and all what
> should has be into [MVP][wikipedia-mvp] version in prime concept brainstorm.

## Table of contents

  - [Key features](#key-features)
    - [Basic general project features](#basic-general-project-features)
    - [Users](#users)
  - [Concept mockups](#concept-mockups)

### Key features

#### Basic general project features

- Create Project (for example: web-frontend, backend, android, ios)
  + Default language
    * language for translation must always be complete;

      IE.: if we set the first default language for the project such as English
      and we will want to change to another, eg a Polish translations for all
      keys (including new ones) for new default language must be fullfiled.

    * Each language has its own settings

- Create groups within a given project detailing the precinct translation

  IE.: Frontend - Dashboard Frontend - introCreatorWidget, Frontend -
  passwordMeterDirective

- Position of translation
  + It is a string or fields pluralism
  + status fields of translation
    * to check (programmer)
    * to approve (translator)
    * accepted (manager / product owner)

- Converting formats the output: JSON, XML
  + Keys
    - The ability to change the size of the letters for the conversion of keys
      (large, small, funniest, camelCase), eg.
      `project_name.dashboard.home_title` => `PROJECT_NAME.DASHBOARD.HOME_TITLE`
    - The ability to change anything pasting the namespace for the project,
      group and name of the key
    - Pluralism for the position of translation



#### Users
- Rights of users (admin, manager / product owner, developer, writer,
  translator, reviewer / tester)
  + Administrator
    * Only he can change the default language for the project (change can only
        occur when a new language is complete in terms of quantities translation
        predecessor)
    * Adding new positions translation
    * Assigns users to project
    * [?] deactivate your account (no changes available, cannot login into
        service)
  + Programmer
    * Adding new positions translation
    * By adding a new key by default means the status translated as "to check" (you can not change, acceptance must be certified by a translator and later by manager)
    * By adding a new key complements to the default language translations
  + Manager / product owner
    * Ultimately accepts or denies translations prepared / corrected by the translator (with the status "for approval")
  + Translator
    * Ability to select / change project
    * Highlighting rows with missing translations


### Concept mockups

[wikipedia-mvp]: https://en.wikipedia.org/wiki/Minimum_viable_product
