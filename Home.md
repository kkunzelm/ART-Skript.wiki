Welcome to the ART-Skript wiki!
Themen

	* Ableitung
	* Koordinatensystem (ohne Vektoren!)
	* 
		* Probleme mit Vektor basiert Koordinatensysteme (z.B cartesianisch und affine)
		* 
			* Vektor existieren nur in Flache Räume
			* 



	* Analytische Wege zur intrinsische Objekte (Endet mit Tensor-Eigenschaft)
	* Tensornotation, dabei werden Matrizen mitgenommen



	* Vektor und Vektor Analysis existiert nur in flache räume -> nicht geeignet für ART als globales Raum, wir müssen was anders machen.
	* Vektoranalysis braucht keine Koordinatensystem -> Beispiel für intrinsische Objekte 
	* Kraft als Vektor "lebt" nicht in der ursprüngliche Raum (Beispiel von Kraft auf Auto: die spitze der Vektor hat keine Bedeutung in der Ursprüngliche Raum)
	* nur cartesianische (d.h. auch in flach Räume) Koordinatensysteme lassen sich mit ein Vektor Basis beschreiben. Koordinate müssen anders definiert werden


separatation of:

	1. tensor notation and geomtric concept (up to gamma)
	2. curvature

this way one can:

	* use vectors (which are only existing in flat space) to introduce all the concept and notation
	* then goes to curved space be noting that:
	* 
		* vectors exist only in flat space. 
		* vectors are very usfull (vector space, dual, tensors,...) and have to be carefully reintroduced in curved space -> tangent space, tangent bundle



leitfaden:

	1. was ist ein Vektor raum (dinge die man mit skalar multiplizieren kann und dann kommutativ addieren kann und geben auch dinge). Vektor Raum sind nützlich für ...
	2. Vektor räume haben mehrere Darstellung

		1. 2 geordnete & parallel Linien als Operator. man kann zeigen, das man kommutativ addieren kann und auch mit Skalar multiplizieren. Bemerkung: Vektor als Operator ist ein Idee die wir wieder sehen werden, (allerdings nicht direkt auf Raum selber sondern auf Funktion) 
		2. ein bekannter Darstellung: Pfeile: damit lässt sich die Addition viel einfach machen. allerdings alle Pfeile mit selbe Richtung, und Länge sind Vertreter von selbe Vektor. Dann konstruiert man ander Darstellung von selbe Vektor durch Parallelogramm -> paralel Transport!
		3. Vektoren kann man addieren und multiplizieren, sie bilden ein Vektor räum:-) Addition braucht parallele Transport!

	3. Vektor Raum kann benutzt werden um Punkte auf ein ebene (allgemeiner in n D) zu identifizieren (mit Basis und so). Dafür muss ein Punkt gesondert gewählt werden (origin).  und von hier aus hat man "ortungsvektorern."

		1. Wo ist die "freiheit von vektor gegangen? eigentlich hat man an origin der tangent raum wo die vektor frei sind! man muss nicht so sehen, aber es wird später hilfreich sein! (auf japanisch verstehen heist "wakarimasu" und heist buchstäglich "teilen", man versteht wenn man ein realität in mehrere bestandteil "teilt"!
		2. wenn Vektoren etwas anders als Ortung darstellen (z.B. Kräfte) dann ist diese Idee (Raum mit ein Punkt assoziiert nützlich (Beispiel von Kraft auf Auto: die spitze der Vektor hat keine Bedeutung in der Ursprüngliche Raum)
		3. damit kann man zu jede Punkt zahlen assoziieren (Koordinate)

	4. Das Problem mit diese Assoziierung, es lässt sich nicht auf gekrümmt Räumen erweitern

		1. Beispiel:  wir versuchen orientierte große kreise Segment auf ein Kugel als "Vektor zu definieren. Es geht nicht u.a. weil die Addition nicht kommutativ ist. Ist es schlimm?ich weiß nicht letztendlich müssen die Koordinate auch immer in ein bestimmt Reihenfolge (erst x dann y) , dann warum nicht auch die Operationen? auf jeden Fall ist es sehr unhangenem, bei jeder Berechnung noch die Reihenfolge der Summanden zu berücksichtigen! und wie sieht es aus auf ein "Kartoffel?" da gibt es so wie so keinen Große Kreise mehr.
		2. wir können mit ein Ebene tangent an einen Punkt probiere und die Projektion der Kugelpunkt auf eben nehmen. Jetzt ist es kommutativ! allerdings keine Vektorraum, da zu "lange" Vektor zu keinen Punkt auf dem Kugel assoziiert ist, und was mit Uneindeutigkeit aus die 2 Halbkugel?
		3. wir können dann die stereographische Projektion (sphere plan) probieren, funktioniert fast bis auf einem Punkt! der weg ist eigentlich richtig aber überraschend Schwer! wir machen was anders um Punkt mit Zahlen zu assoziieren

	5. Koordinatensystem als Menge von Linien.


Vektor Raum

Nach Zahlen, die helfen unsere Welt zu beschreiben, wollen wir auch Raum abstrakt beschreiben.

Definition:

Nützlichkeit: wenn man ein Vektorraum hat, kann an ein "Basis" definieren. Die Nützlichkeit von eine Basis ist, dass man einen ganzen Raum erfassen kann mit nur wenig Elementen (die Basisvektoren). 

Interludium: diese erwies sich als besonders nützlich wenn man lineare Funktionen auf Raum definiert, mit ein Basis braucht man die Wirkung nur auf die Basis, da die Wirkung auf ein beliebige Element lässt sich davon ableiten.

Beispiel: gerade Zahlen sind ein Vektorraum
Gegenbeispiel: ungerade Zahlen bilden nicht so einfach ein Vektorraum!

Darstellung

Affine Räume
