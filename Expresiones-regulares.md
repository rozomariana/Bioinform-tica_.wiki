Para cambiar una palabra por otra en Atom, utiliza el panel "Buscar y reemplazar" 

presionando Ctrl + F (buscar) o Ctrl + Shift + F 

(acento circunflejo ^): Alt Gr + la tecla del símbolo ^

Find All:
^(>\S+)\s+(\w+)\s+(\w+).*
Replace:
$1_$2_$3

(^\>.+)(\|)(\w+\.\w)(\w....)(\w+....)(.*)
$1_$3_$5