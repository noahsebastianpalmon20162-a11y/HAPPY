# HAPPY PLAYGROUND 3D

Mod para **Minecraft Java 1.21.1 + NeoForge** que añade peloteros infantiles gigantes: tubos acolchados,
paredes con aberturas, redes de cuerdas 3D, piscinas de pelotas, trampolines, toboganes funcionales y más.

## Compilar el .jar
Requisitos: JDK 21 y acceso a internet (Gradle descarga Minecraft y NeoForge).

    gradle build            # o ./gradlew build si generás el wrapper con: gradle wrapper
    -> build/libs/happyplayground-1.0.0.jar

También podés subir esta carpeta a un repositorio de GitHub: `.github/workflows/build.yml` compila el `.jar`
y lo deja como artefacto descargable ("Actions" -> última ejecución -> `happyplayground-jar`).

Si `neo_version` en `gradle.properties` ya no existe, usá la última 21.1.x de https://projects.neoforged.net/neoforged/neoforge

## Instalar
Copiá el `.jar` a la carpeta `mods` de un perfil de NeoForge 1.21.1 y abrí el juego.
Las piezas están en 5 pestañas creativas **HP3D**.

## Qué incluye (fase 1)
| Categoría | Contenido |
|---|---|
| Tubos | tubos (3 ejes), columnas, protectores de esquina, barreras, bloques de espuma, 6 colores |
| Paredes | sólida, hueco circular, cuadrado, entrada ovalada, 4 ventanitas, arco alto (2 bloques); plataformas, escaleras, rampas |
| Redes | red vertical (trepable), red horizontal (rebota), túnel, cilindro, pasillo, puente colgante |
| Piscinas | mezcla y 6 colores: hundimiento, ralentización, partículas, sonido, clic derecho = recoger pelota |
| Pelotas | item lanzable (clic derecho) que rebota sin dañar |
| Atracciones | trampolines (rebote creciente, sin daño), barra giratoria animada que empuja |
| Toboganes | abierto / tubo cerrado / tubo transparente; recto, pendiente, curva izq./der. |
| Constructor | item creativo: piscinas cuadrada/circular/gigante; toboganes recto, doble, triple, con curvas, espiral y gigante de 8 pisos (con escalera, plataforma, salida y piscina) |

### Controles
- **Constructor de peloteros**: clic al aire = siguiente modo · Shift+aire = color · clic en bloque = construir · Shift+bloque = estilo (abierto/tubo/transparente).
- **Pieza de tobogán**: mano vacía = cambiar pieza · Shift+mano vacía = rotar.
- **Colisiones**: se generan desde las mismas cajas que el modelo (`tools/gen_models.py` -> `GeneratedShapes.java`).

## Regenerar recursos
    python3 tools/gen_assets.py    # texturas, sonidos .ogg, logo, icono, imagen promocional (Pillow, numpy, ffmpeg)
    python3 tools/gen_models.py    # modelos JSON, blockstates, loot, idiomas y tablas de colisión Java

## Estado y limitaciones honestas
- Este código **no se pudo compilar ni probar dentro del juego** en el entorno donde se escribió (sin acceso a los servidores de NeoForge).
  Puede haber errores de compilación menores o ajustes visuales (p. ej. el ángulo de la pose al deslizarse) que se corrigen rápido.
- Los modelos son bloques JSON con geometría real (varios elementos, huecos reales, redes de cuerdas con nudos), no entidades animadas;
  solo la barra giratoria y la pelota usan renderizado dinámico.
- Pendiente para próximas fases: puertas giratorias, columpios, castillos inflables, laberintos, rodillos, puentes móviles, paneles interactivos,
  tubos curvos, conectores automáticos entre piezas, cinemática de cámara completa.
