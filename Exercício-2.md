class triangulo extends Shape {
     triangulo (String aName){
            super(aName);
            altura=4;
            base = 3;
     }
     public float calculateArea(){
            float area;
            area=altura*base/2;
            return area;
     }
}

O uso de subclasses pode facilitar a manutenção de programas pois ao invés de ter que modificar diversas classes gastante um tempo muito grande podemos apenas modificar a superclasse e com isso poupar um trabalho enorme.