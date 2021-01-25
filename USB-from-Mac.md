# Creare USB bootabile da Mac

In questa guida verrà spiegato passo passo come creare una chiavetta di installazione per macOS e installarlo da zero su un mac.

Questa operazione è consigliata se:
* volete installare macOS in modo pulito 
* volete installare macOS su un nuovo HDD/SSD
* macOS non si avvia più e non va in recovery (vi serve un altro Mac, o consultate le guide per gli altri sistemi operativi)

## Occorrente
1. Un'unità flash USB o un altro volume secondario, formattato come Mac OS esteso, con almeno 12 GB di spazio di archiviazione disponibile
2. Un programma di installazione scaricato per macOS Big Sur, Catalina, Mojave, High Sierra o El Capitan

## Scaricate l'immagine di macOS

Questi link vi porteranno ad una pagina di Mac App Store dove potrete scaricare l'installer
Attenzione, una volta scaricato il Mac proverà ad avviarlo automaticamente e se avete una versione più recente di macOS vi darà un errore, non preoccupatevi di questo e chiudete l'installer, a noi serve solo che sia scaricato, non dovremo avviarlo

1. [Big Sur (macOS 11.0)](https://itunes.apple.com/it/app/macos-big-sur/id1526878132?ls=1&mt=12)
2. [Catalina (macOS 10.15)](https://itunes.apple.com/it/app/macos-catalina/id1466841314?ls=1&mt=12)
3. [Mojave (macOS 10.14)](https://itunes.apple.com/it/app/macos-mojave/id1398502828?ls=1&mt=12)
4. [High Sierra (macOS 10.13)](https://itunes.apple.com/it/app/macos-high-sierra/id1246284741?ls=1&mt=12)
5. [Sierra (macOS 10.12)](https://itunes.apple.com/us/app/macos-sierra/id1127487414?mt=12)
6. [El Capitan (OS X 10.11)](http://updates-http.cdn-apple.com/2019/cert/061-41424-20191024-218af9ec-cf50-4516-9011-228c78eda3d2/InstallMacOSX.dmg)

Prima di El Capitan non ci sono più link ufficiali Apple funzionanti per ottenere l'installer, verranno aggiunti in un secondo momento non appena troveremo file sicuri e affidabili da proporvi


## Creazione chiavetta

Inserite la chiavetta nel vostro Mac e attraverso Utility Disco (app preinstallata solitamente nella cartella utility) formattatela chiamandola esattamente `MyVolume`, questo vi permetterà di poter copiare e incollare i comandi qui sotto senza fare modifiche.
Comodo no?

### Big Sur

```bash
sudo /Applications/Install\ macOS\ Big\ Sur.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```

### Catalina

```bash
sudo /Applications/Install\ macOS\ Catalina.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```

### Mojave

```bash
sudo /Applications/Install\ macOS\ Mojave.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```

### High Sierra

```bash
sudo /Applications/Install\ macOS\ High\ Sierra.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```

### Sierra

```bash
sudo /Applications/Install\ macOS\ Sierra.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```

### El Capitan

```bash
sudo /Applications/Install\ OS\ X\ El\ Capitan.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume --applicationpath /Applications/Install\ OS\ X\ El\ Capitan.app
```

## Installazione

Una volta creata la chiavetta, con il Mac sul quale dovete installare macOS spento, collegate la chiavetta e accendete il Mac tenendo premuto il tasto ALT.

Entrerete nel bootloader, che vi mostrerà i dispositivi avviabili disponibili, tra i quali la chiavetta che avete appena creato. Dovrete solo selezionarla e poi avviare la procedura guidata per l'installazione.