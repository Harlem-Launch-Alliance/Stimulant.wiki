A barometric altimeter is a device which calculates altitude based on measurements of pressure.  We use the BMP388 altimeter which can sense temperature and pressure. 

## Temperature sensor

 measurements of temperature are recorded in degrees Celsius.

## Pressure sensor

Pressure measurements are recorded in the units kPa (kilopascals).  

## How it works

In an electronic altimeter, there is a thin metal component called a pressure transducer which is attached to a vacuum chamber close to 0 psi one side. The other side of the pressure transducer is exposed to the outside atmospheric pressure. This pressure difference causes the metal to stretch or contract in predictable fashion, which also contorts the strain gauge attached to the transducer. Because the wire of the strain gauge is so thin and sensitive, the contortions it experiences are able to alter its electric resistance. The strain gauge current is input to a wheatstone bridge circuit which generates an output voltage signal that carries the pressure data.