1) Prepravljenja funkcija addNewCommand. Razlog je overkill: bespotrebno smo iskomplikovali konverziju iz decimalnog u binarni, jer slanje preko USB-Serijski ide preko fajla, a u fajl mozemo upisati bajtove koje zelimo. 

2) Dodate su funkcije za debagovanje reda i mape, radi provere da li se neka komanda zagubila, i da li se sve salju kao sto je isplanirano, npr: za skretanje pre svih ostalih

3) Dodat je QTimer umesto threadova za slanje podataka. QSerial je neblokirajuca klasa, pa nema potrebe za threadovima,a rad sa threadom nam je pravio problem. 

4) Kod za Arduino je dodat, vrlo slican kodu sa host racunara (RaspberryPi, PC, ...) samo poseduje odredjene funkcije i makroe za rad sa elektronikom, npr: biblioteka Servo.h, pinMode i pinWrite za ukljucivanje i setovanje pinova ...