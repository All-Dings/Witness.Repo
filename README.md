# Werde Zeuge für All-Dings

Wir arbeiten seit einigen Jahren fast rund um die Uhr an unserem
[All-Dings](https://github.com/All-Dings)-Projekt
und wie es damals [begann](https://github.com/All-Dings/0/commit/df322ecea6b01efb9dc4e02e0aaf3d8771fe5875),
weiß [Git](https://de.wikipedia.org/wiki/Git) noch ganz genau:

```text
2026.12.14-16:37@M5:~/All-Dings/111/.Dings/Repositories/0 (Master)$ git log | tail -7
commit df322ecea6b01efb9dc4e02e0aaf3d8771fe5875
Author: Michael Holzheu <michael@holzheu.de>
Date:   Sat Mar 25 03:51:04 2023 +0100

    Add initial content

    Signed-off-by: Michael Holzheu <michael@holzheu.de>
```

Seither ist viel passiert und mittlerweile stecken in All-Dings richtig
viele coole Ideen, wofür wir uns natürlich auch ein bisschen Anerkennung wünschen.

Bei Erfindungen denkt man da ja schnell an Patente, aber wer verdient
eigentlich daran? Dazu hat der frühe deutsche Informatiker und Patent-Anwalt
[Lorenz Hanewinkel](https://de.wikipedia.org/wiki/Lorenz_Hanewinkel)
mal eine schöne [Anekdote (110)](https://youtu.be/jhasuoNy_Pk?t=110s) über seinen damaligen Chef
[Konrad Zuse](https://de.wikipedia.org/wiki/Konrad_Zuse) erzählt ;-)

Damit es uns nicht eines Tages ähnlich ergeht, verfolgen wir einen
anderen Ansatz. Wir möchten, dass die *Wert-Schätzung* dort ankommt, wo die
*Wert-Schöpfung* stattfindet.

Und wenn All-Dings wirklich so gut wird, wie wir glauben, könnte
eines Tages jeder auf diese Weise zeigen, was er geschaffen hat.

Wenn Du uns dabei helfen möchtest, werde Zeuge für All-Dings. Wie einfach das
geht und das Ganze funktioniert, zeigen wir dir im Folgenden.

## Wie können wir in ein paar Jahren noch zeigen, was wir heute schon haben?

In unserem öffentlichen Git-Repository `Witness.Repo` führen wir ein
Verzeichnis unserer Dokumente, Programme und Filme. Wir nennen es den
**Index**. Dort siehst Du für jede erfasste Version, welche Dateien
dazugehören und welche Prüfsummen wir dafür festgehalten haben.

Git verknüpft jeden neuen Stand des Index mit seinen Vorgängern.
Das Prinzip kennst Du vielleicht von einer Block-Chain. So kannst Du
in der Geschichte des Index zurückblättern und nachsehen, in welcher
Fassung eine Prüfsumme zum ersten Mal auftaucht.

**Und hier kommst Du ins Spiel.** Mit `git clone` holst Du dir eine eigene
Kopie von `Witness.Repo`. Mit `git pull` bringst Du sie regelmäßig auf den
neuesten Stand. Die früheren Fassungen bleiben dabei erhalten.

Selbst wenn bei uns eines Tages ein Eintrag verschwinden sollte, kannst
Du als unabhängiger Zeuge noch Jahre später zeigen, was damals in
deiner Kopie stand.

## Wie kannst Du ein Dokument prüfen, ohne es aufzubewahren?

Stell dir eine **Prüfsumme** wie einen digitalen Fingerabdruck vor.
Dein Computer berechnet ihn aus dem Inhalt einer Datei. Wenn Du die Datei
umbenennst, bleibt der Fingerabdruck gleich. Ergänzt Du im Text auch nur
zwei Wörter, sieht er ganz anders aus.

Angenommen, Du hast im letzten Jahr den Index gespeichert. Heute schicken
wir dir zwei Fassungen eines kurzen Berichts über unseren Videorekorder.
Beide Dateien heißen `Bericht.txt`.

**War in der Fassung vom letzten Jahr schon vom Ton die Rede?**

Du lässt deinen Computer die beiden Fingerabdrücke berechnen und
vergleichst sie mit dem Eintrag in deiner Kopie.

| Was Du vergleichst | Digitaler Fingerabdruck |
| --- | --- |
| Eintrag für `Bericht.txt` vom letzten Jahr | `819470c3…` |
| Erster Bericht – „Wir können Videos aufnehmen.“ | `819470c3…` |
| Zweiter Bericht – „Wir können Videos mit Ton aufnehmen.“ | `de8671ef…` |

Der erste Bericht passt zum Eintrag vom letzten Jahr. Die beiden Wörter
„mit Ton“ standen also noch nicht darin. Und das kannst Du feststellen,
obwohl Du den Bericht heute zum ersten Mal liest.

In der Tabelle zeigen wir nur die ersten acht Zeichen. Vergleiche immer
die **vollständigen Prüfsummen**. Stimmen sie überein, hast Du mit sehr
hoher Wahrscheinlichkeit genau die Fassung vor dir, die damals im Index
erfasst wurde.

Wer den Bericht wann geschrieben hat und ob unser Videorekorder damals
wirklich schon Videos aufnehmen konnte, verrät dir die Prüfsumme allein
nicht.

## So wirst Du unter Ubuntu zum Zeugen

Zum Mitmachen brauchst Du nur Git. Du kannst ohne GitHub-Konto und ohne
All-Dings-Installation Zeuge werden. Du lädst den Index samt seiner
Geschichte herunter. Die Filme und die anderen Originaldateien brauchst
Du dafür nicht.

### 1. Git installieren

Öffne mit **Strg+Alt+T** ein Terminal. Wenn Du [Git](https://git-scm.com/install/linux)
schon installiert hast, kannst Du gleich bei Schritt 2 weitermachen.

Gib die beiden Zeilen nacheinander ein und drücke jeweils die
**Eingabetaste**. Falls Ubuntu nach deinem Passwort fragt, tippe es ein
und drücke wieder die Eingabetaste. Dabei bleibt das Passwort unsichtbar.

```sh
sudo apt update
sudo apt install git
```

### 2. Deine Kopie herunterladen

```sh
cd "$HOME"
git clone https://github.com/All-Dings/Witness.Repo.git
cd Witness.Repo
git log -1 --oneline
```

Nach den Fortschrittsmeldungen von Git sah die letzte Zeile bei uns so
aus. Bei dir kann schon ein neuerer Stand auftauchen.

```text
3024df4 Make it German and more Inviting
```

Git legt in deinem persönlichen Verzeichnis den Ordner `Witness.Repo` an.
Der letzte Befehl zeigt dir in einer Zeile die kurze Kennung und die
Beschreibung des neuesten Stands. So einen Stand nennt Git „Commit“.

**Damit bist Du Zeuge für All-Dings. Danke, dass Du mitmachst!**

### 3. Ab und zu die neuesten Einträge abholen

Öffne regelmäßig, zum Beispiel einmal pro Woche, das Terminal und aktualisiere deine Kopie:

```sh
cd "$HOME/Witness.Repo"
ALT=$(git rev-parse HEAD)
git pull --ff-only
git merge-base --is-ancestor "$ALT" HEAD || echo "WARNUNG: Historie wurde umgeschrieben!"
git status --short --branch
```

Mit [git pull](https://git-scm.com/docs/git-pull) holst Du die neuen
Einträge ab. Der Zusatz `--ff-only` sorgt dafür, dass Git anhält, wenn
sich deine Kopie und die auf GitHub unabhängig voneinander
weiterentwickelt haben.

Ist deine Kopie bereits aktuell und unverändert, sieht die Ausgabe
auf Englisch so aus:

```text
Already up to date.
## Master...origin/Master
```

Meldet Git eine erzwungene Aktualisierung (`forced update`), abweichende
Versionsverläufe oder unerwartet `ahead`? **Hebe die Meldung und den
ganzen Ordner auf**, einschließlich des versteckten Verzeichnisses `.git`,
dann solltest du als guter Zeuge deine Kopie mit der eines anderen Kollegen
vergleichen.

Die öffentliche Geschichte darf in All-Dings nicht verändert werden.

**Mehr brauchst Du als Zeuge nicht zu tun.**

## Optional – Mit `witness.py` im Index stöbern

Möchtest Du einmal nachsehen, was im Index steht? Dafür findest Du im
Ordner `Witness.Repo` das Programm `witness.py`. Es funktioniert offline
und braucht nur Python ab Version 3.8.

Falls Du Python noch nicht installiert hast, kannst Du das unter Ubuntu
mit diesem Befehl nachholen.

```sh
sudo apt install python3
```

Ab hier siehst Du unter jedem Befehlsblock die Ausgabe aus unserer
Kopie. Kopiere jeweils nur die Befehle ins Terminal. Der Index wächst
weiter. Bei dir können also schon neue Einträge und Versionen auftauchen.

Mit `head -n 4` siehst Du die ersten vier Zeilen der Hilfe.
Lass `| head -n 4` weg, wenn Du die ganze Hilfe lesen möchtest.

```sh
cd "$HOME/Witness.Repo"
python3 witness.py --help | head -n 4
```

```text
Usage: witness.py [-h] [-verbose] [--index INDEX] [-private {true,false}]
                  {list,show,check,markdown} [Selector]

Read Witness JSONL without an All-Dings Installation.
```

### `list` – Wer hat die Maus gesehen?

Wir suchen eine Maus mit drei Knöpfen. So eine hast Du vielleicht
auch auf deinem Schreibtisch. Unsere sieht so aus:

![Show-Mouse – eine blaue Maus mit drei Knöpfen auf dem Bauch](https://raw.githubusercontent.com/All-Dings/0/1c509524e495eb351ac2fb9d40bd94f91e40da02/577.jpg)

Wie findest Du die Maus im Index, wenn Du nur noch weißt, dass
„Mouse“ im Namen vorkommt?

```sh
python3 witness.py list '*Mouse*'
```

```text
Version / Number  Index Name  Private  File     Hashes
577.V.3           Show-Mouse  false    577.dmd  sha1:1564e26260962cec7480fda09f43c34b4980af3a
577.V.3           Show-Mouse  false    577.jpg  sha1:e29a12920c9e26a76234d2df3e0a48f14c6ffa5f
577.V.3           Show-Mouse  false    577.md   sha1:7df4f8f054195fc25eb8f261c48d43b97dbca3a8
```

Die Sterne lassen vor und hinter `Mouse` beliebige Zeichen zu. Lass die
Anführungszeichen stehen und achte auf die Groß- und Kleinschreibung.
Siehst Du nur die Spaltenüberschriften, gab es keinen Treffer.

Unsere Maus heißt `Show-Mouse` und hat die Dings-Nummer `577`. Du kannst
also nach ihrer Nummer oder ihrem Namen suchen. Mit `grep` lassen wir
uns jeweils nur die Zeile für `577.jpg` anzeigen.

```sh
python3 witness.py list 577 | grep -F ' 577.jpg '
```

```text
577.V.3           Show-Mouse  false    577.jpg  sha1:e29a12920c9e26a76234d2df3e0a48f14c6ffa5f
```

Und jetzt dasselbe mit dem Namen und der Option `-verbose`.

```sh
python3 witness.py list 'Show-Mouse' -verbose | grep -F ' 577.jpg '
```

```text
577.V.3           Show-Mouse  false    577.jpg  sha1:e29a12920c9e26a76234d2df3e0a48f14c6ffa5f, sha256:447323c1e049a5e4ac55e5011dfb554df39de32386ee02dad1f359cb12c237ab
```

Siehst Du den Unterschied? Hinter `sha1:` steht in beiden Zeilen
dieselbe Prüfsumme. Mit `-verbose` kommt eine zweite hinter `sha256:`
dazu. SHA-1 und SHA-256 sind zwei Verfahren, um Prüfsummen zu berechnen.

Ohne Suchbegriff bekommst Du mit `python3 witness.py list` oder
`python3 witness.py list -verbose` die ganze Liste. Sie enthält alle
reservierten Nummern und, soweit vorhanden, die Namen, die jüngsten
Versionen, die Dateien und ihre Prüfsummen.

Mit `-private false` wählst Du die als öffentlich gekennzeichneten
Einträge aus, mit `-private true` die als privat gekennzeichneten.
Dafür gelten die Veröffentlichungsregeln in deiner Kopie.

### `show` – Hat sich die Maus verändert?

Die Dings-Nummer `577` bleibt gleich, auch wenn eine neue Version
hinzukommt. Mit der Nummer allein bekommst Du die jüngste Version in
deiner Kopie.

```sh
python3 witness.py show 577
```

```text
Version / Number  Index Name  Private  File     Hashes
577.V.3           Show-Mouse  false    577.dmd  sha1:1564e26260962cec7480fda09f43c34b4980af3a, sha256:094821c28e0263479f11e44f7a57213a5da05c96efa8c4d73c022d2e5c9f4aab
577.V.3           Show-Mouse  false    577.jpg  sha1:e29a12920c9e26a76234d2df3e0a48f14c6ffa5f, sha256:447323c1e049a5e4ac55e5011dfb554df39de32386ee02dad1f359cb12c237ab
577.V.3           Show-Mouse  false    577.md   sha1:7df4f8f054195fc25eb8f261c48d43b97dbca3a8, sha256:712de04e75dc493707522603877e960a6ad602b5d0f4b275dc75e500f1ab180f
```

Mit `.V.0` und `.V.1` kannst Du die ersten beiden Versionen vergleichen.

```sh
python3 witness.py show 577.V.0
python3 witness.py show 577.V.1
```

```text
Version / Number  Index Name  Private  File     Hashes
577.V.0           Show-Mouse  false    577.jpg  sha1:e29a12920c9e26a76234d2df3e0a48f14c6ffa5f, sha256:447323c1e049a5e4ac55e5011dfb554df39de32386ee02dad1f359cb12c237ab
577.V.0           Show-Mouse  false    577.md   sha1:73f65ccb87f38d2f7f384cf0f11eca8f0428554d, sha256:80b4229a4510d4eff3fe56590606d504ebfa5609d41fe0e7c1a10fba4419032e
Version / Number  Index Name  Private  File     Hashes
577.V.1           Show-Mouse  false    577.dmd  sha1:1564e26260962cec7480fda09f43c34b4980af3a, sha256:094821c28e0263479f11e44f7a57213a5da05c96efa8c4d73c022d2e5c9f4aab
577.V.1           Show-Mouse  false    577.jpg  sha1:e29a12920c9e26a76234d2df3e0a48f14c6ffa5f, sha256:447323c1e049a5e4ac55e5011dfb554df39de32386ee02dad1f359cb12c237ab
577.V.1           Show-Mouse  false    577.md   sha1:528ec27221ea497a3bec7a03a3518b524031a911, sha256:8189986e00c9f2ade971c0057aefccdb96c3405d357b2347695db7f5b29f1772
```

Schau dir die Spalte `File` an. In Version 0 findest Du `577.jpg` und
`577.md`. In Version 1 kommt `577.dmd` hinzu.

Vergleiche jetzt in der Spalte `Hashes` die Prüfsummen von `577.md`.
Die Beschreibung hat sich geändert. Bei `577.jpg` sind die Prüfsummen
gleich geblieben. In beiden Versionen steht dort derselbe Verweis auf
das Bild. Das Original holen wir gleich aus einem älteren Git-Stand.

### `check` – Ist meine Kopie des Index in Ordnung?

```sh
python3 witness.py check
```

```text
Valid format and linked history: 7329 reservations; Migration_Candidate
This checks recorded structure and history hashes, not original file bytes or allocation readiness.
```

Beginnt die Ausgabe mit `Valid format and linked history`, war die
Prüfung erfolgreich. Der Zusatz `Migration_Candidate` bezeichnet den
im Index gespeicherten Status. Du brauchst deswegen nichts zu tun.

`check` prüft den Aufbau des Index und die Prüfsummen der Dateien, in
denen frühere Einträge festgehalten sind. Das geht auch ohne All-Dings.
Wie Du das Bild der Maus selbst prüfst, zeigen wir dir weiter unten.

Wenn Du eine andere Kopie prüfen möchtest, gib vor `check` die Option
`--index` und den Pfad zur Datei `World-Index.jsonl` dieser Kopie an.
Das geht bei allen vier Befehlen.

### `markdown` – Kann ich die Liste in Ruhe durchlesen?

Mit `>` schreibst Du die Liste in eine Datei. Wenn Du den Befehl
wiederholst, überschreibst Du diese Datei:

```console
$ python3 witness.py markdown > "$HOME/Dings_World_Index.md"
```

Die nächsten drei Befehle zeigen dir den Anfang der Liste, unsere Maus und
mit `tail -n 2` die letzten beiden Einträge:

```console
$ head -n 3 "$HOME/Dings_World_Index.md"
```
```text
# Dings World Index

Legacy migration reference: W.V.16901. Latest recorded Versions are shown.
```

```console
$ grep -F ' Show-Mouse' "$HOME/Dings_World_Index.md"
```
```text
* 577.V.3 Show-Mouse
```

```console
$ tail -n 2 "$HOME/Dings_World_Index.md"
```
```text
* 100000000000.V.4 Create-and-Import-new-Dings
* 100000000001 Integrate-ArtCraft-in-All-Dings
```

Jetzt kannst Du `Dings_World_Index.md` in deinem persönlichen Verzeichnis
mit einem Texteditor öffnen. Die Liste enthält einen Eintrag pro Dings,
sortiert nach Nummern. Du kannst die Auswahl mit denselben Suchmustern
einschränken wie bei `list`.

## Die Fingerabdrücke selbst vergleichen

### Ein erster Versuch ohne Dateien

Erinnerst Du dich an die beiden Berichte über den Videorekorder?
Mit diesen Befehlen kannst Du die Fingerabdrücke selbst berechnen.

```sh
printf '%s' 'Wir können Videos aufnehmen.' | sha256sum
printf '%s' 'Wir können Videos mit Ton aufnehmen.' | sha256sum
```

```text
819470c3f981346d9b3cf703b5a9c666d706b1a9f957547a91eff00d019792aa  -
de8671efa25250cd559f097b7c1b1bb63915b87da55242c8e92e5f7ffd42b840  -
```

Erkennst Du die beiden Fingerabdrücke aus der Tabelle wieder? Der Strich
am Zeilenende bedeutet, dass `sha256sum` den Text direkt vom vorherigen
Befehl bekommen hat. Ändere einmal ein einziges Wort und schau, was passiert.

### 1. Das öffentliche Repository `0` herunterladen

Jetzt kannst Du selbst prüfen, ob die Maus hier in der Anleitung zu
dem Eintrag in deiner Kopie von `Witness.Repo` passt.

Das Bild oben kommt direkt aus dem [Repository 0](https://github.com/All-Dings/0).
Dort findest Du auch die früheren Fassungen der Dateien. Hol dir das
Repository einmalig in den Ordner `All-Dings-0` neben `Witness.Repo`.
Nach dem Download zeigt dir `git ls-files` die Dateien der Maus.

```sh
git clone https://github.com/All-Dings/0.git "$HOME/All-Dings-0"
cd "$HOME/All-Dings-0"
git ls-files '577.*'
```

```text
577.dmd
577.jpg
577.md
```

Ab jetzt kannst Du wieder offline weiterarbeiten. Kopiere die folgenden
Befehle der Reihe nach ins Terminal.

### 2. Die Beschreibung der Maus prüfen

Hol dir noch einmal die Kopfzeile und die beiden Zeilen für `577.dmd`
und `577.jpg` aus dem Index. Lass sie zum Vergleichen im Terminal stehen.

```sh
cd "$HOME/Witness.Repo"
python3 witness.py show 577.V.1 | head -n 3
```

```text
Version / Number  Index Name  Private  File     Hashes
577.V.1           Show-Mouse  false    577.dmd  sha1:1564e26260962cec7480fda09f43c34b4980af3a, sha256:094821c28e0263479f11e44f7a57213a5da05c96efa8c4d73c022d2e5c9f4aab
577.V.1           Show-Mouse  false    577.jpg  sha1:e29a12920c9e26a76234d2df3e0a48f14c6ffa5f, sha256:447323c1e049a5e4ac55e5011dfb554df39de32386ee02dad1f359cb12c237ab
```

Zur Version `577.V.1` gehört im Repository `0` der Git-Commit
`39c0d2fc`. Mit `git show` kannst Du die Beschreibung `577.dmd` so
lesen, wie sie damals aussah.

```sh
cd "$HOME/All-Dings-0"
git --no-pager show 39c0d2fc:577.dmd
git show 39c0d2fc:577.dmd | sha256sum
```

```text
▪ Show-Mouse

❗❲My Mouse❳❪577.jpg❫
094821c28e0263479f11e44f7a57213a5da05c96efa8c4d73c022d2e5c9f4aab  -
```

Der letzte Befehl gibt den Inhalt der Datei direkt an `sha256sum`
weiter. Vergleiche die Prüfsumme in der letzten Zeile mit dem Wert
hinter `sha256:` in der Zeile für `577.dmd`. Beide beginnen mit
`094821c2`. Stimmen auch alle weiteren Zeichen überein?

### 3. Wo steckt die Maus?

Versuchst Du jetzt, `577.jpg` im Ordner `All-Dings-0` zu öffnen, findet
dein Rechner die Maus womöglich nicht. Dabei steht sie doch im Index!

All-Dings bewahrt das Bild inzwischen getrennt im Bereich „Big-Data“
auf. Im Repository `0` steht an seiner Stelle ein Verweis, ein sogenannter
symbolischer Link. Mit diesen Befehlen siehst Du den Verweis aus
Version 1 und fügst für die Anzeige einen Zeilenumbruch an.

```sh
git --no-pager show 39c0d2fc:577.jpg
printf '\n'
```

```text
.Big-Data/577-0-bfeb2601a44a2655c24816972be19435b5da6106.jpg
```

**Im Verweis steckt die Prüfsumme des Bildes. Im Witness-Index steht
die Prüfsumme des Verweises.**

Prüfe zuerst den Verweis. Diesmal geben wir seinen Text ohne den
zusätzlichen Zeilenumbruch an `sha256sum` weiter.

```sh
git show 39c0d2fc:577.jpg | sha256sum
```

```text
447323c1e049a5e4ac55e5011dfb554df39de32386ee02dad1f359cb12c237ab  -
```

Vergleiche das Ergebnis mit dem Wert hinter `sha256:` in der Zeile
für `577.jpg` aus `577.V.1`. Die Prüfsumme beginnt mit `447323c1`.

### 4. Und das Bild selbst?

Zum Glück war die Maus schon vor dem Umzug nach „Big-Data“ da.
Im Git-Commit `1c509524` vom 29. März 2023 steckt noch das Originalbild.
Genau diese Fassung ist oben in der Anleitung zu sehen.

```sh
git --no-pager log -1 --oneline 1c509524
git show 1c509524:577.jpg | sha1sum
```

```text
1c509524 Add Show Mouse
bfeb2601a44a2655c24816972be19435b5da6106  -
```

Vergleiche die SHA-1-Prüfsumme mit der langen Zeichenfolge zwischen
`-0-` und `.jpg` im Verweis. Sie beginnt mit `bfeb2601` und endet mit
`b5da6106`.

Stimmen beide Prüfsummen jeweils vollständig überein, passt das Bild
zum Verweis und der Verweis zum Eintrag in deiner Kopie des Index.

Bei anderen Big-Data-Dateien liegt das Original oft nur beim Absender.
Dann kannst Du ihn um die Datei und den ursprünglichen Verweis bitten
und beide genauso prüfen.

Falls dich also in ein paar Jahren jemand fragt, ob unsere Maus damals
schon drei Knöpfe am Bauch hatte, kannst Du es nachprüfen. Danke, dass
Du für uns Zeuge bist!

## Links

- All-Dings auf Holyheu: [Https://YouTube.Com](https://www.youtube.com/playlist?list=PLUm404HeYiNo)
- All-Dings auf LWD: [Https://YouTube.Com](https://www.youtube.com/playlist?list=PLOy267qDB4IM)
