# ESXi practice simulator

Practise VMware ESXi 8 administration in your browser. Nothing to install, no server needed.

**[Open the simulator](https://nezarea.github.io/esxi-simulator/ESXi_Simulator.html)**

This is a training simulation. It is not affiliated with VMware or Broadcom, and it does not control a real server.

## How to start

1. Open the link above.
2. In **Local console**, press **F2** (or click the button).
3. Log in as `root` with the training password `Esxi-Lab1!`. Never type a real password.
4. Do exercise 1: set the static IP. This unlocks the **Web interface**.
5. Follow the 12 exercises on the left. Click **Hint** if you are stuck.

## The four tabs

| Tab | What you do there |
| --- | --- |
| Local console | Set the IP address, DNS and host name, then test the network |
| Web interface | Create datastores, virtual switches, port groups, VMs and users |
| Command line | Type a small set of `esxcli` and `vim-cmd` commands |
| Quiz (français) | Answer 20 questions in French, with explanations |

To use the **Command line**, first enable SSH in **Web interface > Host**. Type `help` to see the supported commands.

## Exam mode

**Start exam mode** gives you 60 minutes to complete the 12 exercises without hints. It erases your current progress, then shows your score at the end.

## Your progress

Progress is saved in your browser only. **Reset lab** starts again from zero.

## Use it offline

Download `ESXi_Simulator.html` and open it in a browser.

---

## En français

Ce simulateur permet de s'entraîner à l'administration de VMware ESXi 8 dans le navigateur, sans rien installer.

1. Ouvrir le [simulateur](https://nezarea.github.io/esxi-simulator/ESXi_Simulator.html).
2. Dans **Local console**, appuyer sur **F2**.
3. Se connecter avec `root` et le mot de passe d'entraînement `Esxi-Lab1!`.
4. Configurer l'adresse IP fixe (exercice 1) pour ouvrir l'interface web.
5. Suivre les 12 exercices, puis faire le quiz en français.

C'est une simulation : elle ne contrôle aucun vrai serveur. Ne jamais saisir un vrai mot de passe.
