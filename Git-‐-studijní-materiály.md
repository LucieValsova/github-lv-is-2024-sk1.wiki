## Základní Git příkazy
- `git clone`
- `git fetch`
- `git branch`
- `git push`
- `git pull`

## Indentifikace pro Git
### Ověření, jak je to nastaveno aktuálně
- `git config user.name`
- `git config user.email`

### Nastavení identifikace pro commity na školních počítačích
- `git config user.name "Jméno Příjmení"`
- `git config user.email "registrační email do GitHubu"`

### Nastavení identifikace pro commity na domácích počítačích
- `git config --global user.name "Jméno Příjmení"`
- `git config --global user.email "registrační email do GitHubu"`

### Zrušení identifikace (pro všechny repa v počítači)
- `git config --global --unset user.name`
- `git config --global --unset user.email`