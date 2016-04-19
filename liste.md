# test liste annidate

Esempio di liste annidate

1.  Questo è il primo punto di una lista di livello 1.
    Sebbene nel file .md posso andare a capo, e indentare
    per la leggibilità tutto questo rimane nel primo
    paragrafo di questo punto.<br>
    Inserendo un tag `<br>` (nel file sorgente usando il backtick
    faccio in modo che qui il tag non venga
    interpretato ma appaia nel documento come `codice`)
    possiamo simulare un secondo paragrafo nel primo
    punto della lista.

1.  Questo è il secondo punto di livello 1.  
    Un altro modo per andare a capo nel documento è
    andare a capo nel sorgente dopo aver lasciato due
    spazi alla fine della riga.  
    Ora provo a inserire un elenco di oggetti in questo
    punto. Vorrei dopo l'elenco poter continuare con
    la trattazione del secondo punto. Il lettore cioè
    dovrebbe intuire che sto riprendendo il secondo punto
    e non pensare ad un terzo punto.

    -   oggetto 1.
    -   oggetto 2.
    -   oggetto 3.

    Eccomi a proseguire il secondo punto.

1.  Questo è il terzo punto. Ora proviamo tutto questo al
    livello 2.

    1.  Questo è il primo punto di una lista di livello 2
        connessa al terzo punto della lista di livello 1.<br>
        Ora provo un elenco dentro il primo punto.

        *   oggetto 1.
        *   oggetto 2.
        *   oggetto 3.

        Eccomi a proseguire il primo punto.

    1.  Questo è il secondo punto della lista di livello 2.

1.  Questo è il quarto punto della lista di livello 1. Qui
    proviamo una lista di livello 3 con un elenco
    all'interno di uno dei suoi paragrafi.

    1.  Primo punto di lista livello 2.

    1.  Secondo punto di lista livello 2.

        1.  Primo punto di lista livello 3.

            1.  Primo punto elenco interno.
            1.  Secondo punto elenco interno.

            Prosegue il primo punto di lista livello 3.

        1.  Secondo punto di lista livello 3.

    Ritorno al livello 1.

1.  altro punto

Interruzione della lista.

1.  altro punto

Ora provo la stessa formattazione con elenchi non numerati.

*   Questo è il primo punto di una lista di livello 1.
    Sebbene nel file .md posso andare a capo, e indentare
    per la leggibilità tutto questo rimane nel primo
    paragrafo di questo punto.<br>
    Inserendo un tag <​br​> (nel file sorgente tra il
    minore e la keyword ho inserito un carattere "ZERO
    WIDTH SPACE" per visualizzare il tag nell'output)
    possiamo simulare un secondo paragrafo nel primo
    punto della lista.

*   Questo è il secondo punto di livello 1.  
    Ora provo a inserire un elenco di oggetti in questo
    punto. Vorrei dopo l'elenco poter continuare con
    la trattazione del secondo punto. Il lettore cioè
    dovrebbe intuire che sto riprendendo il secondo punto
    e non pensare ad un terzo punto.
    *   oggetto 1.
    *   oggetto 2.
    *   oggetto 3.

    Eccomi a proseguire il secondo punto.

*   Questo è il terzo punto. Ora proviamo tutto questo al
    livello 2.

    *   Questo è il primo punto di una lista di livello 2
        connessa al terzo punto della lista di livello 1.<br>
        Ora provo un elenco dentro il primo punto.
        *   oggetto 1.
        *   oggetto 2.
        *   oggetto 3.

        Eccomi a proseguire il primo punto.

    *   Questo è il secondo punto della lista di livello 2.

*   Questo è il quarto punto della lista di livello 1. Qui
    proviamo una lista di livello 3 con un elenco
    all'interno di uno dei suoi paragrafi.

    *   Primo punto di lista livello 2.

    *   Secondo punto di lista livello 2.

        *   Primo punto di lista livello 3.

            *   Primo punto elenco interno.
            *   Secondo punto elenco interno.

            Prosegue il primo punto di lista livello 3.

        *   Secondo punto di lista livello 3.

    Ritorno al livello 1.

*   altro punto

Interruzione della lista.

*   altro punto

Ciao
