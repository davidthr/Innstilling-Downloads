# Innstilling Launcher

[Setja upp nýjan Proxmox-gám eða Raspberry Pi](Install.md)

[Sækja fyrir Windows x64](https://github.com/davidthr/Innstilling-Downloads/releases/latest/download/Innstilling-Setup.exe) · [Sækja fyrir Mac með Apple Silicon](https://github.com/davidthr/Innstilling-Downloads/releases/download/mac-v1.10.55/Innstilling-macOS-arm64.zip) · [Útgáfur](https://github.com/davidthr/Innstilling-Downloads/releases)

Engin innskráning eða GitHub-lykill þarf til að sækja forritið eða leita að uppfærslum. Pakkarnir eru til prófunar. Prófaðu á þinni tölvu utan sýningartíma. Windows-pakkinn hefur ekki verið keyrður á Windows-vél.

Prófunarútgáfa fyrir Windows x64 og Apple Silicon. Mac-pakkinn inniheldur þjón 1.10.55 og Windows-pakkinn þjón 1.10.19. Python og Qt fylgja með. Engin uppsetning á Nginx, Docker eða sýndarvél. Hver tölva keyrir sjálfstæðan þjón með sínum gagnagrunni. Gögn frá öðrum þjóni flytjast ekki sjálfkrafa.

## Fyrsta ræsing

1. Á Windows skaltu opna **Innstilling-Setup.exe** og síðan **Innstilling** á skjáborðinu. Á Mac skaltu afþjappa **Innstilling-macOS-arm64.zip**, færa **Innstilling.app** í Applications og opna það. Windows-pakkinn er án Authenticode-undirskriftar. Mac-pakkinn er undirritaður með Developer ID og staðfestur af Apple (notarization).
2. Veldu starfsmannanet fyrir síma. Á einu neti skaltu halda **Sama og starfsmannanet**. Ef ljósaborðið er á sérneti skaltu velja kort þess. Veldu kort sem þegar eru með IPv4-tölu. Til að aftengja aukakort skaltu fyrst velja sameiginlegt net og staðfesta endurræsingu.
3. Haltu HTTPS á 443 fyrir QR-pörun. Annað laust HTTPS-port virkar fyrir vefviðmótið. OSC-portið er móttökuport Eos á ljósaborðinu. Það tekur ekki yfir vefport Companion á tölvunni. Eos-vistfang má vera autt fyrir vinnu án ljósaborðs.
4. Veldu **Ræsa þjón** og búðu til lykilorð fyrir notandann **admin**. Veldu **Opna stjórnborð**. Vafrinn notar sérstaka staðbundna tengingu á 127.0.0.1. Aðrir á starfsmannaundirnetinu tengjast um HTTPS. Athugaðu að eldveggur tölvunnar leyfi tengingar frá símunum á því neti.
5. Veldu **QR-kóði** og skannaðu í Innstillingu á síma á sama undirneti. Pörun notar opinbert rótarvottorð tölvunnar. Engum einkalykli er deilt og traustsstillingar stýrikerfisins breytast ekki. Við breytt starfsmannavistfang þarf að para aftur. DHCP-frátekt hentar vel.
6. Breyttu stillingum utan sýningartíma, veldu **Endurræsa**, prófaðu tenginguna og staðfestu innan 120 sekúndna. Annars reynir forritið fyrri stillingar. Hafðu bæði kort tengd á meðan.

## Dagleg notkun

Lokun gluggans felur hann ef tákn er tiltækt á valmyndastiku eða tilkynningasvæði. Opnaðu valmynd táknsins og veldu **Hætta** til að loka forritinu. Sjálfvirk ræsing á sér stað við innskráningu notanda. Slökktu á henni fyrir fjarlægingu.

### Mac
Ef þú ert með Launcher 1.0.1 eða eldri þarftu að sækja nýja Mac-pakkann einu sinni. Stöðvaðu þjóninn, veldu **Hætta** og skiptu út Innstilling.app í Applications. Stillingar og gögn haldast á sínum stað.

**Sækja uppfærslur sjálfkrafa** leitar að nýjum Mac-pakka við ræsingu og á sex tíma fresti. Niðurhal fer fram í bakgrunni. Veldu **Leita núna** til að athuga strax. Forritið sannreynir undirritaða útgáfuskrá, stærð, gátsummu og undirskrift appsins.

Þegar uppfærslan er tilbúin skaltu stöðva þjóninn utan sýningartíma og velja **Setja upp … og endurræsa**. Launcher þarf skrifréttindi í möppu forritsins. Hann geymir fyrra appið og skráir slóðina í atvikaskrána. Ef lokaprófun mistekst reynir hann að setja fyrra appið aftur á sinn stað.

### Windows
**Tilkynna nýjar útgáfur** leitar við ræsingu og á sex tíma fresti án GitHub-aðgangs. Veldu **Leita núna** fyrir aukaleit. Smelltu á gula borðann til að sækja nýjan pakka. Forritið sannreynir undirritaðar útgáfuupplýsingar, stærð og SHA-256 áður en það opnar niðurhalsmöppuna. Uppsetning hefst aðeins þegar þú opnar pakkann. Ef þú notar 1.0.0 þarftu að sækja 1.0.1 handvirkt einu sinni.

Notaðu **Atvikaskrá → Opna gagnamöppu** til að finna gögnin. Lokaðu þjóninum áður en þú afritar möppuna og geymdu afrit á vernduðum stað. Hún geymir gagnagrunn og einkalykla. Uppfærsla á sömu tölvu undir sama notanda heldur möppunni.

- Windows notar %LOCALAPPDATA%\InnstillingServer. Eldri Windows-prófunarútgáfan notar sama gagnagrunn. Lokaðu henni fyrst. Nýja forritið gefur út sitt eigið vottorð.
- macOS notar ~/Library/Application Support/InnstillingServer.

Þetta er stakur skjáborðsþjónn. Linux-þjónustur fyrir Google Drive, innbyggt Eos Autosave/Companion og samstillt þjónapar fylgja ekki með. Að keyra við hlið Bitfocus Companion er óháð þeim þjónustum.

[Uppfærslur fyrir Raspberry Pi og Proxmox CT](Linux.md)
