# Tienda de Música Digital — Refactorización con Patrones GoF y SOLID

## 1. Resumen
Se refactorizó una aplicación simple de tienda de música que creaba instrumentos a partir de cadenas con condicionales (`if/else` y `switch`). El objetivo fue eliminar el acoplamiento y hacer el sistema extensible sin modificar la clase principal cada vez que se agrega un instrumento.

**Patrón aplicado:** Factory Method con Registro (catálogo de fábricas).  
**Lenguaje:** C# (.NET Console).  
**Estado:** Listo para compilar y ejecutar.

---

## 2. Problema original (antes de la refactorización)
- La clase `MusicStore` decidía qué clase instanciar según un texto (“Guitar”, “Piano”, etc.).
- Para cada instrumento nuevo se debía editar `MusicStore`, agregando condicionales.
- No existía una abstracción común para los instrumentos (no había interfaz).
- El cliente debía castear (`object` → clase concreta), lo que dificultaba pruebas y mantenimiento.

### Código legado (Link)
- `https://dotnetfiddle.net/imzHhw`: versión sin refactorizar con condicionales y acoplamiento.

```cshar
using System;

namespace MusicStoreLegacy
{
    // Clases concretas sin interfaz común
    public class Guitar
    {
        public void Play()
        {
            Console.WriteLine("Guitar playing: strum-strum");
        }
    }

    public class Piano
    {
        public void Play()
        {
            Console.WriteLine("Piano playing: pling-pling");
        }
    }

    public class Drums
    {
        public void Play()
        {
            Console.WriteLine("Drums playing: boom-tss");
        }
    }

    public class Violin
    {
        public void Play()
        {
            Console.WriteLine("Violin playing: vibrato");
        }
    }

    // Clase principal que decide qué crear con if/else
    public class MusicStore
    {
        // Crea el instrumento a partir de una cadena
        public object CreateInstrument(string type)
        {
            if (type == "Guitar")
            {
                return new Guitar();
            }
            else if (type == "Piano")
            {
                return new Piano();
            }
            else if (type == "Drums")
            {
                return new Drums();
            }
            else if (type == "Violin")
            {
                return new Violin();
            }
            else
            {
                throw new ArgumentException("Unknown instrument type: " + type);
            }
        }

        // También usa condicionales para ejecutar la acción
        public void PlayDemo(string type)
        {
            if (type == "Guitar")
            {
                var g = new Guitar();
                g.Play();
            }
            else if (type == "Piano")
            {
                var p = new Piano();
                p.Play();
            }
            else if (type == "Drums")
            {
                var d = new Drums();
                d.Play();
            }
            else if (type == "Violin")
            {
                var v = new Violin();
                v.Play();
            }
            else
            {
                Console.WriteLine("Instrument not supported: " + type);
            }
        }
    }

    // Punto de entrada
    public class Program
    {
        public static void Main()
        {
            var store = new MusicStore();

            // Uso típico: el código cliente conoce las cadenas exactas
            store.PlayDemo("Guitar");
            store.PlayDemo("Piano");
            store.PlayDemo("Drums");
            store.PlayDemo("Violin");

            // Ejemplo de creación manual y casteo por falta de abstracción
            var obj = store.CreateInstrument("Guitar");
            var guitar = (Guitar)obj; // el cliente debe castear
            guitar.Play();

            // Si cambias el texto, debes tocar la tienda y el cliente
            // store.PlayDemo("Flute"); // no existe, muestra "not supported"
        }
    }
}

```
---

## 3. Código refactorizado (después)
- Se define una interfaz `IInstrument` con `Name` y `Play()`.
- Cada instrumento implementa esa interfaz: `Guitar`, `Piano`, `Drums`, `Violin`.
- Se crea una interfaz de fábrica `IInstrumentFactory` y fábricas concretas: `GuitarFactory`, etc.
- Se introduce un **catálogo/registro** `InstrumentCatalog` que mapea `string key` → `IInstrumentFactory`.
- `MusicStore` depende de la abstracción `IInstrumentCatalog` (Inversión de Dependencias).

### Beneficios
- **Open/Closed:** para agregar instrumentos solo se registra una nueva fábrica. No se modifica `MusicStore`.
- **SRP:** cada clase tiene una sola responsabilidad (instrumento o creación).
- **DIP:** `MusicStore` no conoce clases concretas.
- **Testabilidad:** se puede inyectar un catálogo falso o de prueba.
- **Eliminación de condicionales:** no hay `if/else/switch` para crear ni para usar instrumentos.
- 
### Código legado (Link)
- `https://dotnetfiddle.net/z9gkte`: versión sin refactorizar con condicionales y acoplamiento.
```cshar
// ===============================================================
// Program.cs — Tienda de Música refactorizada con Factory Method
// Catálogo/Registro para eliminar condicionales y aplicar SOLID
// ===============================================================

using System; 
using System.Collections.Generic; 

namespace MusicStoreRefactor 
{
    // ------------------------------
    // 1) ABSTRACCIÓN COMÚN (INTERFAZ)
    // ------------------------------

    public interface IInstrument // Define el contrato que todos los instrumentos deben cumplir
    {
        string Name { get; } // Propiedad de solo lectura: nombre del instrumento (para identificación/logs)
        void Play(); // Método que ejecuta el sonido o comportamiento del instrumento
    }

    // ------------------------------------------
    // 2) IMPLEMENTACIONES CONCRETAS (SRP por clase)
    // Cada clase hace 1 cosa: representar y "tocar" su instrumento
    // ------------------------------------------

    public sealed class Guitar : IInstrument // Clase sellada para evitar herencia no deseada; implementa IInstrument
    {
        public string Name => "Guitar"; // Devuelve el nombre del instrumento
        public void Play() => Console.WriteLine("Guitar playing: strum-strum"); // Simula la ejecución/sonido
    }

    public sealed class Piano : IInstrument // Implementación concreta de un Piano
    {
        public string Name => "Piano"; // Nombre del instrumento
        public void Play() => Console.WriteLine("Piano playing: pling-pling"); // Simulación del sonido del piano
    }

    public sealed class Drums : IInstrument // Implementación concreta de Batería
    {
        public string Name => "Drums"; // Nombre del instrumento
        public void Play() => Console.WriteLine("Drums playing: boom-tss"); // Simulación del sonido de batería
    }

    public sealed class Violin : IInstrument // Implementación concreta de Violín (ejemplo de extensión)
    {
        public string Name => "Violin"; // Nombre del instrumento
        public void Play() => Console.WriteLine("Violin playing: vibrato"); // Simulación del sonido de violín
    }

    // ------------------------------------------------
    // 3) FACTORY METHOD — Fábricas por instrumento
    // Cada fábrica sabe crear su instrumento; evita "new" fuera
    // ------------------------------------------------

    public interface IInstrumentFactory // Contrato para las fábricas concretas
    {
        IInstrument Create(); // Crea y retorna una instancia de IInstrument
    }

    public sealed class GuitarFactory : IInstrumentFactory // Fábrica de Guitarra
    {
        public IInstrument Create() => new Guitar(); // Crea una guitarra; encapsula el "new"
    }

    public sealed class PianoFactory : IInstrumentFactory // Fábrica de Piano
    {
        public IInstrument Create() => new Piano(); // Crea un piano
    }

    public sealed class DrumsFactory : IInstrumentFactory // Fábrica de Batería
    {
        public IInstrument Create() => new Drums(); // Crea una batería
    }

    public sealed class ViolinFactory : IInstrumentFactory // Fábrica de Violín (extensión)
    {
        public IInstrument Create() => new Violin(); // Crea un violín
    }

    // -------------------------------------------------------------------
    // 4) REGISTRO / CATÁLOGO — elimina if/else/switch y permite extensión
    // OCP: Agregar un instrumento = registrar una nueva fábrica
    // DIP: La tienda depende de este catálogo (abstracción), no de concretos
    // -------------------------------------------------------------------

    public interface IInstrumentCatalog // Contrato del catálogo
    {
        IInstrument Create(string key); // Crea un instrumento a partir de una clave (p. ej. "guitar")
        void Register(string key, IInstrumentFactory factory); // Registra o reemplaza una fábrica por clave
        bool Contains(string key); // Verifica si existe una clave registrada
    }

    public sealed class InstrumentCatalog : IInstrumentCatalog // Implementación concreta del catálogo
    {
        // Diccionario clave→fábrica; comparador case-insensitive para facilitar uso de claves
        private readonly Dictionary<string, IInstrumentFactory> _factories =
            new(StringComparer.OrdinalIgnoreCase); // Evita problemas de mayúsculas/minúsculas

        public InstrumentCatalog(IDictionary<string, IInstrumentFactory>? seed = null) // Constructor opcional con "semilla"
        {
            if (seed != null) // Si se provee un conjunto inicial de fábricas...
            {
                foreach (var kv in seed) // Itera por las entradas semilla
                {
                    _factories[kv.Key] = kv.Value; // Copia cada par clave→fábrica al diccionario interno
                }
            }
        }

        public void Register(string key, IInstrumentFactory factory) // Registra una fábrica en tiempo de ejecución
        {
            if (string.IsNullOrWhiteSpace(key)) // Valida que la clave tenga contenido
                throw new ArgumentException("Key inválida.", nameof(key)); // Lanza error si la clave es inválida

            _factories[key] = factory ?? throw new ArgumentNullException(nameof(factory)); // Asigna la fábrica validada
        }

        public bool Contains(string key) => _factories.ContainsKey(key); // Indica si una clave está registrada

        public IInstrument Create(string key) // Crea un instrumento basándose en la clave
        {
            if (!_factories.TryGetValue(key, out var factory)) // Intenta obtener la fábrica registrada para la clave
                throw new KeyNotFoundException( // Si no existe, lanza una excepción clara
                    $"Instrumento no registrado: '{key}'. Regístralo en el catálogo.");

            return factory.Create(); // Usa la fábrica para instanciar el instrumento (encapsula el "new")
        }
    }

    // --------------------------------------------------------
    // 5) APLICACIÓN — MusicStore depende de ABSTRACCIONES (DIP)
    // No conoce clases concretas, solo el catálogo
    // --------------------------------------------------------

    public sealed class MusicStore // Clase de aplicación que orquesta el uso del catálogo
    {
        private readonly IInstrumentCatalog _catalog; // Dependencia: catálogo de instrumentos

        public MusicStore(IInstrumentCatalog catalog) // Inyección de dependencias por constructor
        {
            _catalog = catalog ?? throw new ArgumentNullException(nameof(catalog)); // Guarda la dependencia validada
        }

        public IInstrument GetInstrument(string key) => _catalog.Create(key); // Devuelve una instancia según la clave

        public void DemoPlay(string key) // Método de demostración que "toca" el instrumento creado
        {
            var instrument = _catalog.Create(key); // Solicita creación al catálogo (no usa condicionales)
            instrument.Play(); // Invoca el comportamiento común de la interfaz
        }
    }

    // ---------------------------------------------------
    // 6) BOOTSTRAP — Configura registros por defecto
    // Centraliza el "alta" de fábricas; aquí se extiende el sistema
    // ---------------------------------------------------

    public static class Bootstrap // Clase estática para inicializar el sistema
    {
        public static MusicStore BuildDefaultStore() // Crea una tienda preconfigurada
        {
            // Diccionario de fábricas iniciales (semilla)
            var seed = new Dictionary<string, IInstrumentFactory>
            {
                ["guitar"] = new GuitarFactory(), // Registra la fábrica de guitarra para la clave "guitar"
                ["piano"]  = new PianoFactory(),  // Registra la fábrica de piano para la clave "piano"
                ["drums"]  = new DrumsFactory(),  // Registra la fábrica de batería para la clave "drums"
            };

            var catalog = new InstrumentCatalog(seed); // Crea el catálogo con la semilla anterior

            catalog.Register("violin", new ViolinFactory()); // Ejemplo de extensión en tiempo de ejecución

            return new MusicStore(catalog); // Devuelve la tienda con el catálogo inyectado
        }
    }

    // -----------------------
    // 7) PUNTO DE ENTRADA MAIN
    // -----------------------

    public class Program // Clase de arranque del ejecutable de consola
    {
        public static void Main() // Método principal que ejecuta el programa
        {
            var store = Bootstrap.BuildDefaultStore(); // Construye la tienda con el catálogo configurado

            store.DemoPlay("guitar"); // Demostración: crear y tocar guitarra
            store.DemoPlay("piano");  // Demostración: crear y tocar piano
            store.DemoPlay("drums");  // Demostración: crear y tocar batería
            store.DemoPlay("violin"); // Demostración: crear y tocar violín

            // Ejemplo de error controlado si se descomenta:
            // store.DemoPlay("flute"); // Lanzaría KeyNotFoundException: "Instrumento no registrado: 'flute'."
        }
    }
}
```

---

## 4. Principios SOLID aplicados
- **Single Responsibility (SRP):** instrumentos tocan; fábricas crean; el catálogo resuelve; la tienda orquesta.
- **Open/Closed (OCP):** nuevas funcionalidades (nuevos instrumentos) se agregan por extensión (registro), no por modificación.
- **Liskov Substitution (LSP):** cualquier `IInstrument` es sustituible por otro en el cliente.
- **Interface Segregation (ISP):** interfaz pequeña y enfocada (`IInstrument`).
- **Dependency Inversion (DIP):** `MusicStore` depende de `IInstrumentCatalog` (abstracción).

---

## 5. Diagramas UML

![UML Refactor](./docs/img/MusicStoreSNFactorizar.png)  
*Figura 1. Diagrama UML de la versión original.*


![UML Refactor](./docs/img/MusicStoreFactorizado.png)  
*Figura 2. Diagrama UML de la versión refactorizada.*

---
