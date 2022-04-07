# Täringumäng

## Autorid: Reena Seeba, Hanna Vallner

## Kirjeldus
Täringumäng on programm, kus simuleeritakse täringute veeretamist. Korraga saab veeretada kuni viit täringut ja üks mängija saab järjest veeretada 3 korda. Veeretamiste jooksul peab mängija välja sorteerima täringud, mida ta tahab lisada oma käigu lõpptulemusse. Lõpptulemusest saab ta valida ühe kindla silmade arvu ja kõik sellise silmade arvuga täringud loetakse kokku ning nende summa korrutatakse antud silmade arvuga. Saadud korrutis lisatakse punkti tabelisse reale, mis vastab antud täringute silmade arvule. Ühe mängu jooksul saab ühele reale lisada ainult ühe tulemuse ja seda muuta ei saa. Mängu lõpus liidetakse iga mängija punktid kokku, võrreldakse mängijate lõppskoore ja väljastatakse, kes on võitja. Viigi korral väljastatakse viiki jäänud mängijad.

## Mängu reeglid
1. Mängijate arv saab olla 1-4 mängijat.
2. Iga mängija saab ühe käigu ajal veeretada täringuid 3 korda.
3. Peale igat veeretamist saab mängija panna veeretatud täringud täringutest kõrvale endale sobivad täringud.
4. Kõrvale pandud täringuid mängulauale ehk veeretamisele tagasi panna ei saa.
5. Peale käigu lõppemist saab mängija valida kõrvale pandud täringutest, millise silmade arvuga täringute summa lisatakse punktitabelisse.
6. Punktitabelisse ühele reale saab lisada punkte mängu jooksul vaid ühe korra.
7. Mängu võidab mängija, kelle lõppskoor kõikide tabeli punktide summana on kõige suurem.

## Programmi klassid ja nende peamised meetodid
### Täring
Peamiseks eesmärgiks on täringu silmade arvu genereerimine vahemikus [1-5].
### Mängija
Peamiseks eesmärgiks on lisada ja salvestada mängija saadud punkte punktitabelisse. Selleks on loodud kaks erinevat listi ning tähtsamad meetodid on get ja set meetodid.
### Laud
Klass, kus toimub kogu mängu tegevus. 
Peamised meetodid on set meetodid kahe “Täring” tüüpi listi (veeretamisel olevate ja kõrvale pandud täringute) jaoks. 
Lisaks neile on väga olulised meetod veereta (rekursiivne), millega toimub mängija jaoks tema käik. 
Teiste oluliseimate meetodite hulka kuuluvad:
Meetod vali, millega mängija sorteerib enda jaoks välja sobivad täringud.
Meetod käiguLõpp, millega mängija käigu lõpus saab valida, millise silmade arvuga täringud soovib ta kanda oma punktitabelisse.
### Peaklass
Kuvatakse mängu alguses mängureeglid, küsitakse mängijate arvu ja nimesid ning alustatakse mängu.

## Edasiarendused
Programm töötab ja seda saab kasutada, seega eesmärk sai saavutatud. Kindlasti tahame programmi edasi arendada, et tekiks graafiline kasutajaliides ja ehk ka päris yahtzee, kus saab punkte ka erinevate teatud täringu silmade arvu kombinatsioonide eest.

