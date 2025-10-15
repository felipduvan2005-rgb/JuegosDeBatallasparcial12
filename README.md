# Parcial II - Programación II
Proyecto de ejemplo con criaturas, interfaces, composición y un simulador de batalla.

## Ejecutar (con Maven)
1. Compilar: `mvn compile`
2. Ejecutar simulador: `mvn exec:java -Dexec.mainClass="com.example.batallas.SimuladorBatalla"`
3. Tests: `mvn test`

## Estructura
- `src/main/java/...` Código fuente
- `src/test/java/...` Pruebas con JUnit5
- `docs/` (sugerido) capturas de PRs y evidencia del flujo Git

## Flujo Git recomendado
- Crear ramas por persona: `git checkout -b feat/<nombre>-tarea`
- Commits pequeños y descriptivos
- Abrir PRs y revisar antes de mergear
Sugerencia para evidencia:
  * git commit -m "Ana: agregar clase Criatura"
  * git commit -m "Jose: agregar clase Arma"
.package com.example.batallas.armas;

public class Arma {
    private String nombre;
    private int danhoAdicional;

    public Arma(String nombre, int danhoAdicional) {
        this.nombre = nombre;
        this.danhoAdicional = danhoAdicional;
    }

    public String atacarConArma() {
        return String.format("Ataca con %s (daño adicional %d)", nombre, danhoAdicional);
    }

    public int getDanhoAdicional() {
        return danhoAdicional;
    }

    public String getNombre() {
        return nombre;
    }
}
package com.example.batallas.criaturas;

import com.example.batallas.interfaces.Magico;
import java.util.ArrayList;
import java.util.List;

public class Mago extends Criatura implements Magico {
    private List<String> hechizos;

    public Mago(String nombre, int salud, int fuerza) {
        super(nombre, salud, fuerza);
        this.hechizos = new ArrayList<>();
    }

    @Override
    public void atacar(Criatura objetivo) {
        int dano = this.fuerza;
        if (!hechizos.isEmpty()) {
            String hechizo = hechizos.get(0);
            System.out.printf("%s (Mago) usa hechizo '%s' contra %s.%n", nombre, hechizo, objetivo.getNombre());
            dano += this.fuerza;
        } else {
            System.out.printf("%s (Mago) lanza un ataque mágico básico contra %s.%n", nombre, objetivo.getNombre());
        }
        if (armaEquipada != null) dano += armaEquipada.getDanhoAdicional();
        System.out.printf("Daño total infligido: %d%n", dano);
        objetivo.defender(dano);
    }

    @Override
    public void defender(int daño) {
        this.salud -= daño;
        System.out.printf("%s (Mago) recibe %d de daño. Salud ahora: %d%n", nombre, daño, salud);
    }

    @Override
    public void aprenderHechizo(String nombreHechizo) {
        hechizos.add(nombreHechizo);
        System.out.printf("%s (Mago) aprendió el hechizo: %s%n", nombre, nombreHechizo);
    }

    @Override
    public void lanzarHechizo(Criatura objetivo) {
        if (hechizos.isEmpty()) {
            System.out.printf("%s no conoce hechizos y realiza un ataque físico.%n", nombre);
            atacar(objetivo);
            return;
        }
        String hechizo = hechizos.remove(0);
        int dano = this.fuerza * 2;
        if (armaEquipada != null) dano += armaEquipada.getDanhoAdicional();
        System.out.printf("%s (Mago) lanza %s a %s por %d.%n", nombre, hechizo, objetivo.getNombre(), dano);
        objetivo.defender(dano);
    }
}
package com.example.batallas.criaturas;

public class Guerrero extends Criatura {

    public Guerrero(String nombre, int salud, int fuerza) {
        super(nombre, salud, fuerza);
    }

    @Override
    public void atacar(Criatura objetivo) {
        int dano = this.fuerza;
        if (armaEquipada != null) dano += armaEquipada.getDanhoAdicional();
        System.out.printf("%s (Guerrero) ataca con su fuerza por %d puntos.%n", nombre, dano);
        objetivo.defender(dano);
    }

    @Override
    public void defender(int daño) {
        this.salud -= daño;
        System.out.printf("%s (Guerrero) recibe %d de daño. Salud ahora: %d%n", nombre, daño, salud);
    }
}
package com.example.batallas.criaturas;

import com.example.batallas.interfaces.Volador;

public class Dragon extends Criatura implements Volador {

    public Dragon(String nombre, int salud, int fuerza) {
        super(nombre, salud, fuerza);
    }

    @Override
    public void atacar(Criatura objetivo) {
        int danoBase = this.fuerza * 2;
        if (armaEquipada != null) danoBase += armaEquipada.getDanhoAdicional();
        System.out.printf("%s (Dragon) lanza un ataque ígneo a %s por %d puntos.%n", nombre, objetivo.getNombre(), danoBase);
        objetivo.defender(danoBase);
    }

    @Override
    public void defender(int daño) {
        this.salud -= daño;
        System.out.printf("%s (Dragon) recibe %d de daño. Salud ahora: %d%n", nombre, daño, salud);
    }

    @Override
    public void volar() {
        System.out.printf("%s (Dragon) despega y toma ventaja táctica.%n", nombre);
    }

    @Override
    public void aterrizar() {
        System.out.printf("%s (Dragon) aterriza.%n", nombre);
    }
}
package com.example.batallas.interfaces;

import com.example.batallas.criaturas.Criatura;

public interface Magico {
    void aprenderHechizo(String nombreHechizo);
    void lanzarHechizo(Criatura objetivo);
}
package com.example.batallas.interfaces;

public interface Volador {
    void volar();
    void aterrizar();
}

package com.example.batallas;

import com.example.batallas.criaturas.Criatura;
import com.example.batallas.interfaces.Volador;
import com.example.batallas.interfaces.Magico;
import com.example.batallas.armas.Arma;
import com.example.batallas.criaturas.Dragon;
import com.example.batallas.criaturas.Mago;

public class SimuladorBatalla {

    public static void simular(Criatura c1, Criatura c2) {
        System.out.println("===== INICIO BATALLA =====");
        System.out.printf("%s VS %s%n", c1.getNombre(), c2.getNombre());

        int turno = 0;
        while (c1.estaViva() && c2.estaViva()) {
            turno++;
            System.out.printf("%n--- Turno %d ---\n", turno);
            if (turno % 2 == 1) {
                ejecutarAccion(c1, c2);
            } else {
                ejecutarAccion(c2, c1);
            }
        }
        System.out.println("===== FIN BATALLA =====");
        if (c1.estaViva()) {
            System.out.printf("Ganador: %s%n", c1.getNombre());
        } else {
            System.out.printf("Ganador: %s%n", c2.getNombre());
        }
    }

    private static void ejecutarAccion(Criatura atacante, Criatura objetivo) {
        if (atacante instanceof Volador) {
            ((Volador) atacante).volar();
        }
        if (atacante instanceof Magico) {
            ((Magico) atacante).lanzarHechizo(objetivo);
        } else {
            atacante.atacar(objetivo);
        }
        if (atacante instanceof Volador) {
            ((Volador) atacante).aterrizar();
        }
    }

    public static void main(String[] args) {
        Arma espada = new Arma("Espada Antigua", 5);
        Dragon draco = new Dragon("Draco", 60, 8);
        Mago merlin = new Mago("Merlín", 40, 6);

        merlin.aprenderHechizo("Bola de fuego");
        merlin.equiparArma(espada);

        simular(draco, merlin);
    }
}



<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
<modelVersion>4.0.0</modelVersion>
<groupId>com.example.batallas</groupId>
<artifactId>parcial2</artifactId>
<version>1.0-SNAPSHOT</version>
<properties>
<maven.compiler.source>17</maven.compiler.source>
<maven.compiler.target>17</maven.compiler.target>
<junit.version>5.9.3</junit.version>
</properties>
<dependencies>
<dependency>
<groupId>org.junit.jupiter</groupId>
<artifactId>junit-jupiter</artifactId>
<version>${junit.version}</version>
<scope>test</scope>
</dependency>
</dependencies>
<build>
<plugins>
<plugin>
<groupId>org.codehaus.mojo</groupId>
<artifactId>exec-maven-plugin</artifactId>
<version>3.1.0</version>
<configuration>
<mainClass>com.example.batallas.SimuladorBatalla</mainClass>
</configuration>
</plugin>
<plugin>
<artifactId>maven-surefire-plugin</artifactId>
<version>3.0.0-M7</version>
</plugin>
</plugins>
</build>
</project>
