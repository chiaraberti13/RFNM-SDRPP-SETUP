<p align="center"><img src="assets/banner.svg" alt="RFNM SDR++ Setup" width="100%"></p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-maintained-F2C94C?style=flat-square" alt="Mantenuto">
  <img src="https://img.shields.io/badge/category-SDR%20%26%20RADIO-22D3EE?style=flat-square" alt="SDR e radio">
  <img src="https://img.shields.io/badge/stack-Shell-8B949E?style=flat-square" alt="Shell">
  <img src="https://img.shields.io/badge/licence-GPL--3.0-2EA043?style=flat-square" alt="GPL-3.0">
</p>

> Installazione automatizzata di SDR++ con supporto hardware nativo RFNM e SoapySDR.

<p align="center"><a href="SECURITY.md">Sicurezza</a> · <a href="LICENSE">Licenza</a> · <a href="https://github.com/chiaraberti13/Rfnm-sdrpp-setup/issues">Segnala un problema</a></p>

---

## Funzioni dello script

Lo script `setup_rfnm_sdrpp.sh` installa le dipendenze di sistema, compila `librfnm`, configura il modulo `soapy-rfnm` e compila il fork SDR++ con il supporto RFNM e Soapy abilitato.

## 🗺️ Diagramma dell’architettura

```mermaid
flowchart TD
    accTitle: Architettura di RFNM-SDRPP-SETUP
    accDescr: Lo script di installazione compila entrambi i plugin di ingresso di SDR++. Durante la ricezione il plugin nativo usa direttamente librfnm, mentre il plugin SoapySDR accede alla stessa libreria tramite il driver soapy-rfnm.
    app["SDR++"] --> native["rfnm_source"]
    app --> generic["soapy_source"]
    generic --> soapy["SoapySDR"]
    soapy --> driver["soapy-rfnm"]
    driver --> lib["librfnm"]
    native --> lib
    lib --> hw["Hardware RFNM"]

    classDef core fill:#23313a,stroke:#7193a7,color:#f4f7f8;
    classDef output fill:#2b3035,stroke:#8b959e,color:#f4f7f8;
    class native,generic,driver core;
    class lib,hw output;
```

Lo script di installazione compila entrambi i plugin di ingresso di SDR++. Durante la ricezione il plugin nativo usa direttamente librfnm, mentre il plugin SoapySDR accede alla stessa libreria tramite il driver soapy-rfnm.

## Avvio rapido

```bash
git clone https://github.com/chiaraberti13/Rfnm-sdrpp-setup.git
cd Rfnm-sdrpp-setup
chmod +x setup_rfnm_sdrpp.sh
./setup_rfnm_sdrpp.sh
```

Al primo avvio è consigliato utilizzare un profilo pulito:

```bash
sdrpp --root /tmp/sdrpp-clean
```

Per rimuovere componenti e configurazioni installati dallo script:

```bash
chmod +x reset_rfnm_sdrpp.sh
./reset_rfnm_sdrpp.sh
```

## Componenti

- `librfnm`: driver e intestazioni RFNM;
- `soapy-rfnm`: integrazione con SoapySDR;
- `SDR++`: fork con correzioni specifiche per RFNM.

## Sicurezza e responsabilità

Verifica sempre gli script prima di eseguirli con privilegi elevati. Per le segnalazioni consulta [SECURITY.md](SECURITY.md).

## Riferimenti

- [SDR++ upstream](https://github.com/AlexandreRouma/SDRPlusPlus)
- [Fork SDR++ con supporto RFNM](https://github.com/chiaraberti13/SDRPlusPlus)
- [librfnm](https://github.com/rfnm/librfnm)
- [soapy-rfnm](https://github.com/rfnm/soapy-rfnm)

## Licenza

Distribuito con [licenza GNU GPL-3.0](LICENSE).

## Comunità e collaborazione

- [Come contribuire](CONTRIBUTING.md)
- [Codice di condotta](CODE_OF_CONDUCT.md)
- [Segnalazioni di sicurezza](SECURITY.md)
- [Accessibilità e limiti delle verifiche](ACCESSIBILITY.md)
- [Segnalare un problema o proporre un miglioramento](https://github.com/chiaraberti13/RFNM-SDRPP-SETUP/issues/new/choose)
- [Licenza del progetto](LICENSE)
