Für die Zusammenarbeit an diesem Projekt hier ein paar Regeln technischer Natur:

- Änderungen bitte in einem eigenen Feature-Branch
- Patches und Pull Requests müssen ohne Konflikte auf master/HEAD mergen (oder, falls anders vereinbart, auf den anderen Branch)
- Wenn Änderungen vom Haupt-Repository zurück fließen sollen, dann müssen die Änderungen via `git rebase` angewendet werden. So werden merge-Commits vermieden. Ein Beispiel für einen Arbeitsablauf um Feature X zu implementieren:
  ```
git clone git@github.com:ckruse/cforum.git
cd cforum
git checkout -b feature_x
# hier die Änderungen
git fetch origin
git rebase origin/master
git push -u ogigin/feature_x
# ggfls auch mit force:
git push -fu ogigin/feature_x
```

- `push.default` sollte immer auf `matching` stehen, am besten global (setzen via `git config --global push.default matching`). Das verhindert, dass man andere Branches aus Versehen überschreibt.
- Commit messages sollten dem Git-Standard-Schema entsprechen: die erste Zeile enthält eine kurze Zusammenfassung, dann folgt eine Leerzeile und ein Beschreibungstext. Die maximale Zeilenlänge beträgt 72 Zeichen. Die Zusammenfassung ist das wichtigste, verschiedenste Git-Kommandos zeigen nur diese an (z.B. `git rebase -i`)!
  
  Commit-Nachrichten sollten deskriptiv sein. Ein Beispiel für eine schlechte Commit-Message wäre z.B. `fix typo`. Eine bessere Nachricht wäre `fix typos in several localization files`. Wenn der Commit sich auf ein Issue bezieht, dann kann (und sollte) das durch Erwähnung klargestellt werden. Vorangestellte Schlüssenworte wie `Fix` oder `Close` verändern dabei auch den Status des Issues, siehe auch [diesen Blog-Eintrag](https://github.com/blog/1386-closing-issues-via-commit-messages).
- Die Änderungen eines Commits sollten thematisch zusammen gehören. Es macht z.B. keinen Sinn pro Typo einen Commit zu erstellen. Genau so wenig Sinn macht es, haufenweise Änderungen in einen Commit zu packen.

