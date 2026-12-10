# Relatório — Etapa 2: Ingestão de Dados (ESP32 → PC → Edge Impulse)

* **Integrantes:** <Seu Nome Completo> e <Nome do Colega>
* **Bancada:** 06 (`sis-emb-2026-bancada-06`)
* **Projeto Edge Impulse:** `1173950` / `movimento-bancada-6`

---

## Q1 — Por que não colocar leitura I²C e `printf` direto no *callback* do `esp_timer`?

O *callback* do `esp_timer` é executado em uma tarefa de alta prioridade compartilhada e segue a lógica de uma rotina de interrupção (ISR), devendo ser curto e não bloqueante. A leitura via barramento I²C e a escrita na UART com `printf` (cerca de 2,2 ms por linha de ~25 caracteres a 115200 bps) são operações mais lentas e podem bloquear ou atrasar o sistema. Por isso, o *callback* apenas sinaliza o semáforo binário (`xSemaphoreGive`), deixando a leitura e o `printf` para a tarefa dedicada `tarefa_amostragem`.

---

## Q2 — Taxa medida e Experimentos Provocados

* **Taxa medida pelo `01_leitor_serial.py` (configuração padrão, `PERIODO_US = 16000`):** `62.5 linhas/s`.

| # | Experimento | Resultado observado | Explicação física / técnica |
|---|---|---|---|
| 1 | Protoboard virada / inclinada  | `accZ` em torno de `-9,7` a `-9,8 m/s²` (com `accX` e `accY` perto de `-3,5 m/s²`) | A componente da gravidade passa a incidir no sentido oposto ao eixo +Z do acelerômetro de acordo com a inclinação. |
| 2 | Protoboard de lado / em pé  | `accX` sobe para ≈ `9,5–9,8 m/s²`, enquanto `accZ` cai para ≈ `1,3–1,4 m/s²` | A gravidade se projeta sobre o eixo horizontal alinhado à vertical, confirmando que alterar a orientação muda as leituras de repouso e quebra o contrato do modelo. |
| 3 | `PERIODO_US = 10000`  | Taxa subiu para `100.0 linhas/s` (e retornou a `62.5 linhas/s` ao voltar para `16000`) | Um período de 10 ms gera 100 amostragens por segundo, alterando a frequência de amostragem em relação aos 62,5 Hz esperados pelo impulso. |
| 4 | `MPU_RANGE = 0` (±2 g) + agitação  | Em `4.1.png`, `accZ` satura em `-19.6133 m/s²` durante movimentos fortes | Com fundo de escala de ±2 g, acelerações maiores ceifam o sinal no limite de ~±19,61 m/s² (2 × 9,80665 m/s²), distorcendo a forma de onda e o espectro. |
<img width="480" height="270" alt="1" src="https://github.com/user-attachments/assets/ae0c3090-be45-4dd3-878a-23e329a56d9e" />
<img width="480" height="270" alt="2" src="https://github.com/user-attachments/assets/8e159471-385d-4e84-b1fb-ea24eab8d980" />
<img width="480" height="270" alt="2(1)" src="https://github.com/user-attachments/assets/4ecd3298-e415-49ea-ad8e-816a359c766f" />
<img width="369" height="267" alt="3" src="https://github.com/user-attachments/assets/3b316357-3933-45f5-97b9-61faca2a21d4" />
<img width="233" height="119" alt="4 1" src="https://github.com/user-attachments/assets/a2622975-1a8b-4418-9a63-a6cfdf600329" />
<img width="305" height="192" alt="4 2" src="https://github.com/user-attachments/assets/e1dd2d75-f0f6-4a04-8d7a-393cdcc0c436" />

