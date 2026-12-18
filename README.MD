<div align="center">

# 🏔️ Mountain Shooter

**Jogo de nave 2D (shoot 'em up) desenvolvido em Python & Pygame**  
*2D shoot 'em up game developed in Python & Pygame*

<p>
  <img src="[https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)" alt="Python" />
  <img src="[https://img.shields.io/badge/Pygame-2.x-00A86B?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Pygame-2.x-00A86B?style=for-the-badge&logo=python&logoColor=white)" alt="Pygame" />
  <img src="[https://img.shields.io/badge/UNINTER-Engenharia%20de%20Software-003366?style=for-the-badge](https://img.shields.io/badge/UNINTER-Engenharia%20de%20Software-003366?style=for-the-badge)" alt="UNINTER" />
  <img src="[https://img.shields.io/badge/Status-Personalizado-orange?style=for-the-badge](https://img.shields.io/badge/Status-Personalizado-orange?style=for-the-badge)" alt="Status" />
</p>

<p>
  <a href="#-português">🇧🇷 Português</a>  |  <a href="#-english">🇺🇸 English</a>
</p>

</div>

---

## 🇧🇷 Português

<details open>
<summary><b>Clique para expandir / recolher a versão em Português</b></summary>
<br>

**Mountain Shooter** é um jogo de ação 2D no estilo *shoot 'em up* desenvolvido em Python com a biblioteca **Pygame**.

Este projeto faz parte da disciplina de **Engenharia de Software da UNINTER**. A base foi inspirada no repositório original [MountainShooter](https://github.com/DoutorWho/MountainShooter), porém realizei **diversas alterações e ajustes ao meu gosto** para personalizar a jogabilidade, o ritmo e a experiência final.

### 🎮 Modos de Jogo
* **1 Player (Singleplayer):** Enfrente as ondas de inimigos sozinho e tente bater seu recorde.
* **2 Players – Cooperativo:** Jogue em dupla para sobreviver e derrotar os inimigos juntos.
* **2 Players – Competitivo:** Dispute diretamente quem conquista a maior pontuação.
* **Score:** Visualize o ranking com as melhores pontuações salvas.

### 🕹️ Controles

| Ação | Jogador 1 (Player 1) | Jogador 2 (Player 2) |
| :--- | :---: | :---: |
| **Mover para cima** | `↑` | `W` |
| **Mover para baixo** | `↓` | `S` |
| **Mover para esquerda** | `←` | `A` |
| **Mover para direita** | `→` | `D` |
| **Atirar** | `Ctrl Direito` | `Ctrl Esquerdo` |

### 🛠️ Tecnologias Utilizadas
* **Python 3**
* **Pygame**
* **SQLite3** *(armazenamento do ranking/score, se aplicável)*

### ✨ Personalizações Feitas
* **Ajuste no spawn dos inimigos:** correção para que nasçam corretamente fora da borda direita da tela (`WIN_WIDTH + 10`) e avancem suavemente.
* **Balanceamento de combate:** modificação na cadência de tiro (`ENTITY_SHOT_DELAY`) e velocidade dos projéteis dos inimigos.
* **Ajustes gerais:** calibração de constantes em `Const.py` para um ritmo de partida mais dinâmico.

### 🚀 Como Executar

```bash
# 1. Clone o repositório
git clone https://github.com/DoutorWho/MountainShooter.git

# 2. Entre na pasta do projeto
cd SEU_REPOSITORIO

# 3. Instale o Pygame
pip install pygame

# 4. Inicie o jogo
python main.py
```

</details>

---

## 🇺🇸 English

<details>
<summary><b>Click to expand / collapse the English version</b></summary>
<br>

**Mountain Shooter** is a 2D *shoot 'em up* action game built in Python using the **Pygame** library.

This project was developed as part of the **Software Engineering course at UNINTER**. It is based on the original [MountainShooter](https://github.com/DoutorWho/MountainShooter) repository, with **several custom tweaks and adjustments made to my liking** to personalize the gameplay, pacing, and overall experience.

### 🎮 Game Modes
* **1 Player (Singleplayer):** Face enemy waves solo and try to beat your high score.
* **2 Players – Cooperative:** Team up with a friend to survive and defeat enemies together.
* **2 Players – Competitive:** Compete head-to-head for the highest score.
* **Score:** View the leaderboard with the top saved scores.

### 🕹️ Controls

| Action | Player 1 | Player 2 |
| :--- | :---: | :---: |
| **Move Up** | `↑` | `W` |
| **Move Down** | `↓` | `S` |
| **Move Left** | `←` | `A` |
| **Move Right** | `→` | `D` |
| **Shoot** | `Right Ctrl` | `Left Ctrl` |

### 🛠️ Technologies Used
* **Python 3**
* **Pygame**
* **SQLite3** *(for leaderboard/score storage, if applicable)*

### ✨ Customizations Made
* **Enemy spawn adjustment:** fixed enemy spawning so they properly appear outside the right edge of the screen (`WIN_WIDTH + 10`) and advance smoothly.
* **Combat balancing:** tweaked enemy fire rate (`ENTITY_SHOT_DELAY`) and projectile speed.
* **General tuning:** adjusted game constants in `Const.py` for a more dynamic gameplay pace.

### 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/DoutorWho/MountainShooter.git

# 2. Navigate to the project folder
cd SEU_REPOSITORIO

# 3. Install Pygame
pip install pygame

# 4. Run the game
python main.py
```

</details>

---

<div align="center">
  <sub>Projeto educacional • Inspirado em <a href="[https://github.com/DoutorWho/MountainShooter](https://github.com/DoutorWho/MountainShooter)">DoutorWho/MountainShooter</a></sub>
</div>
