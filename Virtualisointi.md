# Virtuaaliympäristöt

Työasemiin asennettiin virtualisointia varten Mikrosoft hyper-V ja VMWare Workstation pro.

## Hyper-V

Hyper -V otettiin käyttöön lisäämällä siihen liittyvät Windows ominaisuudet (feature) ohjauspaneelin avulla `Control Panel - Programs and Features`

<img width="445" height="433" alt="image" src="https://github.com/user-attachments/assets/b7bbcf0c-5aa1-41bf-9aaf-5e0b8dd507cd" />



Valitsemalla Hyper -V valintaruudun asennetaan kaikki komponentit:

<img width="415" height="368" alt="image" src="https://github.com/user-attachments/assets/aa4cc720-9f82-4473-a77b-f74ac6015108" />

### Hyper -V-Hallinta oikeudet 
Jotta tietokoneen käyttäjät pääsevät luomaan uusia Hyper -V järjestelmiä, heille on annettava oikeudet käyttää hyper -v Manager -sovellusta. Se tehdään lisäämällä käyttäjä paikalliseen `Hyper -V Admistrator`käytäjä ryhmään. Jos halutaan, että kaikki toimialueen käyttäjät saavat luoda ja konfiguroida virtualikoneita virtuaalikoneita, lisätään toimialueen `domain user`paikallisen `Hyper-V administrator`-ryhmän jäseneksi. Asetus tehdään seuraavasti.

Avaa `Control Panel` ja sieltä `User Accounts`

<img width="463" height="510" alt="image" src="https://github.com/user-attachments/assets/50ceab84-0719-47d8-951a-ad789728a225" />

Paina `Manage user Accounts`, siirry `Advanced` -välilehedele ja paina `Advanced` nappulaa. Avautuvasta ikkunasta valitaan `hyper-v Mangers`-ryhmä:

<img width="921" height="549" alt="image" src="https://github.com/user-attachments/assets/c3a8d0d7-1927-4179-8ca3-5ccfdd493949" />

Ryhmän avaamisen jälkeen painetaan `Add...`-painiketta ja lisätään toimialueeseen (Location starasoft.intra) `Domain users`ryhmä. Lisäksi lisätään paikallisessa asenuksessa käytetty tunnus ryhmään. 