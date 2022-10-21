## Flow 
0. First of all, you need to have [poetry](https://python-poetry.org/docs/) dependency manager installed
1. Fork project, clone and move to new branch for development (optional)
2. Run `poetry install` to install dependencies
3. Make some changes. The best way to test lib is to create telegram bot and set `BOT_TOKEN` env variable, then run examples.
4. Push changes to your repo
5. Create PR to `master` from your fork, don't forget to describe changes

## Translations

### Add new language

1. Extract translatable strings
```bash
pybabel extract --input-dirs=aiogram_forms --project=aiogram-forms -o locales/aiogram_forms.pot
```

2. Create new language (don't forget to change language code!)
```bash
pybabel init -i locales/aiogram_forms.pot -d locales -D aiogram_forms -l be
```

3. Compile
```bash
pybabel compile -d locales -D aiogram_forms
```

### Update existing translations
1. Extract translatable strings
```bash
pybabel extract --input-dirs=aiogram_forms --project=aiogram-forms -o locales/aiogram_forms.pot
```

2. Update strings in translations
```bash
pybabel update -d locales -D aiogram_forms -i locales/aiogram_forms.pot
```

3. Compile
```bash
pybabel compile -d locales -D aiogram_forms
```
