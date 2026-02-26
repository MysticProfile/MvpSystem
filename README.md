# MvpSystem

Plugin para **SCP: Secret Laboratory** (EXILED/LabAPI) que implementa un sistema MVP (Most Valuable Player) al final de cada ronda.

## Funcionalidad

- Trackea estadísticas de jugadores durante la ronda (kills, assists, daño, etc.).
- Muestra ranking MVP al final del round.
- Incluye parches Harmony para tracking avanzado.
- Compatible con EXILED y LabAPI.
- Muestra estadísticas en lobby entre rounds.

## Configuración

| Opción | Descripción | Default |
|--------|-------------|---------|
| `IsEnabled` | Activa/desactiva el plugin | `true` |
| `Debug` | Muestra logs de depuración | `false` |
| `ShowLobbyStats` | Muestra estadísticas en lobby | `true` |

## Compilación

```bash
dotnet build .\MvpSystem\MvpSystem.csproj -c EXILED
```

## Instalación

Copiar `MvpSystem-EXILED.dll` a `EXILED/Plugins/` y reiniciar el servidor.
