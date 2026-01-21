📌 Acest repository conține implementările și testele realizate pe parcursul unor laboratoare practice. Scopul general este dezvoltarea unui mediu complet de verificare pentru un modul hardware, utilizând 
SystemVerilog. 
Verificarea include generare de stimuli, monitorizare, verificare formală și măsurare de acoperire.
Începând de la definirea interfețelor și a testbench-ului, se construiește treptat un mediu de verificare complet, modular și reutilizabil.

Fiecare laborator adaugă o componentă esențială: pachete randomizate, BFMs (Bus Functional Models), generatoare, monitoare, scoreboard-uri, teste direcționate și randomizate, precum și metrici de acoperire. 
Accentul este pus pe verificare automatizată, modularitate, utilizarea programării orientate pe obiect și respectarea protocoalelor de comunicație.

🔹 Conținutul laboratoarelor:

✅ Lab 1 – Testbench și Interfețe
-Definirea interfeței de comunicație între mediu și DUT.
-Implementarea top-level testbench.
-Conectarea semnalelor de intrare și ieșire prin modporturi.
-Utilizarea interface și clocking block.

✅ Lab 2 – Clasa Packet și Primul Test
-Definirea clasei Packet cu câmpuri randomizabile.
-Constrângeri de validare a structurii pachetului.
-Primul test funcțional: generare și trimitere pachet către DUT.

✅ Lab 3 – Clasa Environment și BaseUnit
-Introducerea OOP în mediu: BaseUnit ca clasă de bază.
-Definirea clasei Environment care conține toate modulele.
-Crearea unui fișier include.sv centralizat.

✅ Lab 4 – Bus Functional Models (BFMs) și Generatoare
-Crearea generatoarelor de pachete (input și output).
-Definirea BFM-urilor pentru fiecare canal al DUT.
-Sincronizare cu clock și respectarea protocolului DUT.

✅ Lab 5 – Monitoare
-Implementarea monitoarelor pentru canale de intrare și ieșire.
-Monitoarele observă activitatea pe interfețe și salvează date în mailbox.
-Modularitate și independență între componente.

✅ Lab 6 – Scoreboard și Verificări de Protocol
-Scoreboard-ul compară outputul real cu cel așteptat.
-Adăugarea verificărilor de protocol (ex: lungimea pachetului, semnal err).
-Verificare automată a comportamentului corect al DUT.

✅ Lab 7 – Diverse Tipuri de Teste și test_end()
-Implementarea de teste:
-Funcționale
-De eroare (ex: paritate greșită)
-Random
-Stress
-Definirea task-ului test_end() pentru încheiere controlată a simulării.

✅ Lab 8 – Funcțional Coverage
-Definirea covergroup, coverpoint, cross.
-Acoperirea completă a valorilor generate la intrare.
-Analiza gradului de acoperire al testelor.
