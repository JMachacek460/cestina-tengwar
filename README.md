Tento program slouží pro přepis českého textu do Tengwaru
Přečte text uložený v souboru vstup.txt a vytvoří podle příslušné šablony template.tex

tengwar_output.tex
a
tengwar_output.pdf

Běžný text by se měl převést dobře, ale může nastat několik nepříjemností.
Pokud narazí na znak, který neumí převést (např. podtržítko) skončí to chybou :-(
Toto je příklad:
konec řádku bez znaku konce odstavce použij křížek #jinak se napíše tengwar znak pro konec
pokud se nějaké slovo samo správně nerozláme na slabiky, můžeš rozdělení na slabiky vnutit pomocí tabulatoru
ko	ule k	oule koule #