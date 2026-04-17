# Medidor de Energia Ultra-Low Power

![Status do Projeto](https://img.shields.io/badge/Status-Desenvolvimento-yellow)
![PCB](https://img.shields.io/badge/PCB-KiCad-green)

## Descrição
Circuito eletrônico ideal para realizar a medição de energia de circuitos de ultra-low power, com alta precisão em escala de baixa corrente e tensão.

<p align="center">
<img width="701" height="320" alt="Imagem4" src="https://github.com/user-attachments/assets/d5fc544b-517a-4054-82bc-e69456d59f09" />
</p>

---

## Descrições técnicas

- Realiza medições de Tensão, Corrente, Potência e Energia de até 8 canais de entrada;
- Permite medições Low-Side e High-Side;
- Envio dos dados via USB tipo C;
- Detecta tensões de barramento de 0V a 36V;
- Detecção no lado de alta ou de baixa tensão;
- Informa corrente, tensão e potência;
- Alta precisão:
  - Erro de ganho: 0,1% (máximo);
  - Desvio: 10 μV (máximo);
- Opções de média configuráveis;
- Possui três botões e três LEDs, ambos para propósitos gerais.

---

## Estrutura do repositório
Os arquivos de hardware foram desenvolvidos utilizando o KiCad 9.0.
- **`.kicad_pcb`**: Layout da placa de circuito impresso (Board).
- **`.kicad_sch`**: Esquemático eletrônico do sistema (Schematic).
- **`.kicad_pro`**: Gerenciador de projeto do KiCad (Project).

---

## Autor
**Dr. Luiz Fernando Pinto de Oliveira**

*Engenheiro Eletrônico especializado em Sistemas Embarcados e Ultra-Low Power.*
- **Website:** [FAPLO](https://faplo.webnode.page/)
- **LinkedIn:** [lfpo](https://www.linkedin.com/in/lfpo/)

---

Shield: [![CC BY-NC-ND 4.0][cc-by-nc-nd-shield]][cc-by-nc-nd]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-NoDerivs 4.0 International License][cc-by-nc-nd].

[![CC BY-NC-ND 4.0][cc-by-nc-nd-image]][cc-by-nc-nd]

[cc-by-nc-nd]: http://creativecommons.org/licenses/by-nc-nd/4.0/
[cc-by-nc-nd-image]: https://licensebuttons.net/l/by-nc-nd/4.0/88x31.png
[cc-by-nc-nd-shield]: https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg
