# Mothercore v0.4.2 : adaptation Intel Arc 140V (mémoire partagée)

Correctif du code source de [motherforge/mothercore](https://github.com/motherforge/mothercore) `v0.4.2`
(commit `3adc953`), sous la même licence GPL-3.0. **Non testé sur une vraie Arc 140V.**

## Ce qui change

- Détection de la mémoire partagée par D3D12 (`UMA`), et non par le nom de la puce.
- La puce est traitée comme une carte ayant un quart de la RAM, avec un minimum de 6 Go :
  environ 8 Go sur un PC de 32 Go, 6 Go sur un PC de 16 Go. Avant, seule la petite part dédiée comptait.
- Cette taille limite aussi le budget mémoire, pour laisser de la RAM au jeu et à Windows.
  `--card-budget <Mo>` la remplace.
- Réglages conseillés par le lanceur : 1080p, FSR qualité, 30 i/s, Series S, génération d'images désactivée.
  Ils sont prudents et n'ont pas été mesurés.
- Le lanceur ne signale plus de Resizable BAR à activer, sans objet ici.

Les cartes graphiques séparées gardent leur comportement.

## Compiler sous Windows

Il faut Git, Rust, les outils de compilation C++ de Visual Studio et le SDK Windows.

```powershell
git clone --branch v0.4.2 https://github.com/motherforge/mothercore
cd mothercore
git apply C:\chemin\vers\arc140v-uma.patch
cargo build --release --locked -p mothercore
.\target\release\mothercore.exe adapter
```

La dernière commande doit afficher l'Arc 140V, sa taille en Mo et `uma=on`.
Ensuite, dans le lanceur, page du jeu, appliquer les réglages conseillés pour ce PC.
