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

Git legt in deinem persönlichen Verzeichnis den Ordner `Witness.Repo` an.
Der letzte Befehl zeigt dir in einer Zeile die kurze Kennung und die
Beschreibung des neuesten Stands. So einen Stand nennt Git „Commit“.

**Damit bist Du Zeuge für All-Dings. Danke, dass Du mitmachst!**

### 3. Ab und zu die neuesten Einträge abholen

Öffne dazu regelmäßig ein Terminal, zum Beispiel einmal pro Woche.

```sh
cd "$HOME/Witness.Repo"
git pull --ff-only
git status --short --branch
```

Mit [git pull](https://git-scm.com/docs/git-pull) holst Du die neuen
Einträge ab. Der Zusatz `--ff-only` sorgt dafür, dass Git anhält, wenn
sich deine Kopie und die auf GitHub unabhängig voneinander
weiterentwickelt haben.

Wenn deine Kopie aktuell und unverändert ist, zeigt dir der letzte
Befehl nur eine Zeile an.

```text
## Master...origin/Master
```

Meldet Git eine erzwungene Aktualisierung (`forced update`), abweichende
Versionsverläufe oder unerwartet `ahead`? **Hebe die Meldung und den
ganzen Ordner auf**, einschließlich des versteckten Verzeichnisses `.git`.
Gerade dann lohnt es sich, deine Kopie mit der eines anderen Zeugen zu
vergleichen.

**Mehr brauchst Du als Zeuge nicht zu tun.**

## Optional – Mit `witness.py` im Index stöbern

Möchtest Du wissen, welche Filme wir schon gemacht haben? Oder prüfen,
ob deine Kopie des Index in Ordnung ist? Dafür findest Du im Ordner
`Witness.Repo` das Programm `witness.py`.

Es funktioniert offline und braucht nur Python ab Version 3.8.
Unter Ubuntu kannst Du Python bei Bedarf mit `sudo apt install python3`
installieren. Die eingebaute Hilfe gibt dir einen Überblick.

```sh
cd "$HOME/Witness.Repo"
python3 witness.py --help
```

### `list` – Wie finde ich einen Film wieder?

Du suchst einen Film und erinnerst dich nur noch an „Johnnys Runde“?
Probier es mal mit dieser Suche.

```sh
python3 witness.py list '*Johnnys-Runde*'
```

Im Index steht `Johnnys-Runde` mit Bindestrich. Die Sterne lassen vor
und hinter dem Suchbegriff beliebige Zeichen zu. Lass die Anführungszeichen
stehen und achte auf die Groß- und Kleinschreibung.
Siehst Du nur die Spaltenüberschriften, gab es keinen Treffer.

Du kannst auch nach einem anderen Wort oder nach dem Anfang einer
Dings-Nummer suchen.

```sh
python3 witness.py list '*Parking*' -verbose
python3 witness.py list '40000756*'
```

Ohne Suchbegriff bekommst Du die ganze Liste. Sie ist ziemlich lang.

```sh
python3 witness.py list
python3 witness.py list -verbose
```

Die Tabelle zeigt die reservierten Nummern und, soweit vorhanden, die
eingetragenen Namen, die jüngsten Versionen, die Dateien und ihre
Prüfsummen. SHA-1 und SHA-256 sind zwei Verfahren, um Prüfsummen zu
berechnen. Normalerweise siehst Du nur SHA-1. Mit `-verbose` kommt
SHA-256 dazu. Bei einer Suche steht `-verbose` hinter dem Suchmuster.

Mit `-private false` wählst Du die als öffentlich gekennzeichneten
Einträge aus, mit `-private true` die als privat gekennzeichneten.
Dafür gelten die Veröffentlichungsregeln in deiner Kopie.

### `show` – Was hat sich von einer Version zur nächsten geändert?

Bei der Suche nach „Johnnys Runde“ findest Du unter anderem
`Johnnys-Runde-LWD-Movie-Cut-V0.mp4`. Dieses Dings hat die Nummer
`400007566`. Die Nummer bleibt gleich, auch wenn eine neue Version
hinzukommt.

```sh
python3 witness.py show 400007566
python3 witness.py show 400007566.V.2
python3 witness.py show 400007566.V.3
```

Mit der Nummer allein bekommst Du die jüngste Version in deiner Kopie.
Mit `.V.2` und `.V.3` wählst Du gezielt zwei Versionen zum Vergleich aus.
Das `V0` im Namen des Films gehört übrigens zum Titel.

Schau dir die Spalte `File` an. Bei Version 2 siehst Du die beiden
Begleitdokumente `400007566.dmd` und `400007566.md`. Bei Version 3 kommt
der Film `400007566.mp4` hinzu.

Und was ist mit den beiden Begleitdokumenten? Vergleiche für jede Datei
die Prüfsummen in der Spalte `Hashes`. Sie sind in beiden Versionen
gleich geblieben. Die Reihenfolge der Zeilen hat sich aber geändert.

### `check` – Ist meine Kopie des Index in Ordnung?

```sh
python3 witness.py check
```

Beginnt die Ausgabe mit `Valid format and linked history`, war die
Prüfung erfolgreich. Der Zusatz `Migration_Candidate` bezeichnet den
im Index gespeicherten Status. Du brauchst deswegen nichts zu tun.

`check` prüft den Aufbau des Index und die Prüfsummen der Dateien, in
denen frühere Einträge festgehalten sind. Das geht auch ohne All-Dings.
Wie Du ein Dokument oder einen Film selbst prüfst, zeigen wir dir
weiter unten.

Wenn Du eine andere Kopie prüfen möchtest, gib vor `check` die Option
`--index` und den Pfad zur Datei `World-Index.jsonl` dieser Kopie an.
Das geht bei allen vier Befehlen.

### `markdown` – Kann ich die Liste in Ruhe durchlesen?

```sh
python3 witness.py markdown > "$HOME/Dings_World_Index.md"
```

Jetzt kannst Du `Dings_World_Index.md` in deinem persönlichen Verzeichnis
mit einem Texteditor öffnen. Die Liste enthält einen Eintrag pro Dings,
sortiert nach Nummern. Du kannst die Auswahl mit denselben Suchmustern
einschränken wie bei `list`. Das Zeichen `>` leitet die Ausgabe in eine
Datei um. Wenn Du den Befehl wiederholst, überschreibst Du diese Datei.

## Die Fingerabdrücke selbst vergleichen

### Ein erster Versuch ohne Dateien

Erinnerst Du dich an die beiden Berichte über den Videorekorder?
Mit diesen Befehlen kannst Du die Fingerabdrücke selbst berechnen.

```sh
printf '%s' 'Wir können Videos aufnehmen.' | sha256sum
printf '%s' 'Wir können Videos mit Ton aufnehmen.' | sha256sum
```

Die erste Prüfsumme beginnt mit `819470c3`, die zweite mit `de8671ef`.
Ändere einmal ein einziges Wort und schau, was passiert.

### Und jetzt „Johnnys Runde“

Ruf im Ordner `Witness.Repo` noch einmal die Prüfsummen von Version 3
auf. Du brauchst sie gleich für beide Vergleiche.

```sh
python3 witness.py show 400007566.V.3
```

Für die folgenden Beispiele nehmen wir an, dass die Dateien in deinem
Ordner `Downloads` liegen. Falls Du sie woanders gespeichert hast, passe
die Pfade entsprechend an. Auch ohne die Dateien kannst Du den letzten
Schritt ausprobieren.

**Das Begleitdokument kannst Du direkt prüfen.**

```sh
sha256sum "$HOME/Downloads/400007566.dmd"
```

Suche in der Ausgabe von `witness.py` die Zeile für `400007566.dmd`.
Hinter `sha256:` steht die Prüfsumme, die mit `5280db0b` beginnt.
Stimmt sie Zeichen für Zeichen mit der Ausgabe von `sha256sum` überein?

Auf diese Weise kannst Du auch einige ältere Bilder und Docker-Images
prüfen.

### Den Film prüfen

Bei „Johnnys Runde“ kommt ein Schritt dazu. All-Dings bewahrt den Film
getrennt im Bereich „Big-Data“ auf. Im ursprünglichen All-Dings-Repository
liegt an seiner Stelle ein Verweis auf die Filmdatei, ein sogenannter
symbolischer Link.

**Im Verweis steckt die Prüfsumme des Films. Im Witness-Index steht
die Prüfsumme des Verweises.**

So sieht der Verweis für „Johnnys Runde“ in Version 3 aus.

```text
.Big-Data/400007566-0-efcb7a5531aa81d93c2d957a549ad00f1e92c2ff.mp4
```

**1. Passt der Film zum Verweis?**

```sh
sha1sum "$HOME/Downloads/400007566.mp4"
```

Vergleiche die SHA-1-Prüfsumme mit der langen Zeichenfolge zwischen
`-0-` und `.mp4` im Verweis. Sie beginnt mit `efcb7a55` und endet mit
`1e92c2ff`.

**2. Passt der Verweis zum Index?**

Diesen Schritt kannst Du auch ohne den Film ausprobieren. Der Befehl
`printf` gibt den Verweis ohne zusätzlichen Zeilenumbruch aus.
So berechnet `sha256sum` die Prüfsumme für genau den Text, den All-Dings
gespeichert hat.

```sh
printf '%s' '.Big-Data/400007566-0-efcb7a5531aa81d93c2d957a549ad00f1e92c2ff.mp4' | sha256sum
```

Vergleiche das Ergebnis mit dem Wert hinter `sha256:` in der Zeile für
`400007566.mp4`. Er beginnt mit `e636ea49`.

Stimmen alle Zeichen überein, passt der Verweis zum Eintrag im Index.
Wenn auch die Prüfsumme aus Schritt 1 vollständig übereinstimmt, weißt
Du, dass der Film zu diesem Eintrag gehört.

Wenn Du eine andere Big-Data-Datei prüfen möchtest, bitte den Absender
um den ursprünglichen Verweis. Er hat die Form
`.Big-Data/NUMMER-GENERATION-SHA1.FORMAT`. Die Nummer kann zu einem
anderen Dings gehören, das dieselbe Datei verwendet.

Vielleicht hast Du vor Jahren nur den Index aufgehoben und siehst den
Film heute zum ersten Mal. Gerade dann ist deine Kopie für uns wertvoll.
Du kannst selbst nachprüfen, ob dieser Film zu dem Eintrag passt, den Du
damals schon hattest. Danke dafür!

## Links

- All-Dings auf Holyheu: [Https://YouTube.Com](https://www.youtube.com/playlist?list=PLUm404HeYiNo)
- All-Dings auf LWD: [Https://YouTube.Com](https://www.youtube.com/playlist?list=PLOy267qDB4IM)
