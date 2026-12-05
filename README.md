
# Projeto de um Dispensador Eletrônico de Medicamentos

## Trabalho de Conclusão de Curso — Engenharia Eletrônica

**Autor:** Léo Nicolau Pavan  
**Instituição:** Universidade Tecnológica Federal do Paraná (UTFPR) — Campus Campo Mourão  
**Orientador:** Prof. Dr. Andre Luiz Regis Monteiro  
**Ano:** 2026

---

## 1. Sobre o projeto

Este repositório disponibiliza o código-fonte do dispensador eletrônico de medicamentos desenvolvido como Trabalho de Conclusão de Curso do Bacharelado em Engenharia Eletrônica da Universidade Tecnológica Federal do Paraná (UTFPR), Campus Campo Mourão.

O projeto consiste em um sistema embarcado baseado na placa Arduino Mega 2560, equipada com o microcontrolador ATmega2560, destinado a auxiliar na organização e no acompanhamento dos horários de administração de medicamentos.

O equipamento integra dispositivos de entrada, interface gráfica, controle temporal, armazenamento não volátil e mecanismos de sinalização visual e sonora.

Seu funcionamento é realizado localmente, sem necessidade de conexão com a internet.

---

## 2. Funcionalidades implementadas

O *software* embarcado apresenta as seguintes funcionalidades:

- Cadastro de até 20 medicamentos distintos.
- Seleção individual dos sete dias da semana.
- Configuração de até quatro horários diários por medicamento.
- Consulta, edição e exclusão dos medicamentos cadastrados.
- Validação de horários entre 00:00 e 23:59.
- Impedimento de horários duplicados para o mesmo medicamento e dia da semana.
- Armazenamento e recuperação dos registros na memória EEPROM interna ao ATmega2560.
- Controle de data e hora por meio de um módulo RTC.
- Ajuste manual e sincronização do relógio.
- Interface gráfica em *display* TFT de 2,4 polegadas.
- Entrada de informações por teclado matricial 3×4 e teclado PS/2.
- Acionamento de alertas visuais e sonoros nos horários programados.
- Indicação de reabastecimento associada à programação semanal.
- Funcionamento com alimentação por *power bank*.

---

## 3. Componentes eletrônicos utilizados

| Componente | Quantidade |
|---|---:|
| Arduino Mega 2560 | 1 |
| *Display* TFT LCD *Shield* MCUFRIEND de 2,4 polegadas | 1 |
| Módulo de relógio de tempo real DS1307 | 1 |
| Teclado matricial 3×4 | 1 |
| Teclado com interface PS/2 | 1 |
| LEDs indicadores dos dias da semana | 7 |
| *Buzzer* para sinalização sonora | 1 |
| Resistores de 220 Ω | 7 |
| *Power bank* Pineng PN-951 de 10.000 mAh | 1 |
| Carregador USB | 1 |
| Cabos e conectores elétricos | Conforme necessidade |

A estrutura física do equipamento foi desenvolvida no Autodesk Fusion 360 e fabricada por impressão 3D.

---

## 4. Desenvolvimento do software embarcado

O programa foi desenvolvido em linguagem C++, utilizando o ambiente Arduino IDE.

Sua implementação está organizada em 31 blocos numerados de 00 a 30, acompanhados de comentários explicativos sobre as principais funções e procedimentos empregados.

A programação contempla:

- Inicialização e configuração dos periféricos.
- Estruturas de dados e organização dos medicamentos.
- Processamento dos comandos dos teclados.
- Cadastro, consulta, edição e exclusão de medicamentos.
- Validação e ordenação dos horários.
- Armazenamento e recuperação dos registros na EEPROM.
- Sincronização e ajuste do relógio de tempo real.
- Verificação dos horários programados.
- Acionamento dos alertas luminosos e sonoros.
- Desenvolvimento e atualização das interfaces gráficas.
- Gerenciamento de mensagens e estados do sistema.

Os comentários presentes no código facilitam a compreensão da arquitetura do *software*, da execução das funções e da interação entre os componentes eletrônicos.

---

## 5. Bibliotecas utilizadas

| Biblioteca | Finalidade |
|---|---|
| [MCUFRIEND_kbv](https://github.com/prenticedavid/MCUFRIEND_kbv) | Controle do *display* TFT |
| [Adafruit_GFX](https://github.com/adafruit/Adafruit-GFX-Library) | Implementação dos elementos gráficos da interface |
| [Keypad](https://github.com/Chris--A/Keypad) | Leitura do teclado matricial 3×4 |
| [PS2Keyboard](https://github.com/PaulStoffregen/PS2Keyboard) | Comunicação com o teclado PS/2 |
| [Wire](https://docs.arduino.cc/learn/communication/wire/) | Comunicação pelo barramento I²C |
| [RTClib](https://github.com/adafruit/RTClib) | Leitura e ajuste das informações do relógio de tempo real |
| [EEPROM](https://docs.arduino.cc/learn/built-in-libraries/eeprom/) | Armazenamento não volátil das informações cadastradas |

Também são utilizadas bibliotecas nativas da linguagem C++ e recursos específicos da plataforma AVR.

### Observação sobre a biblioteca PS2Keyboard

Para permitir o reconhecimento das teclas de função do teclado PS/2, foi utilizada uma versão adaptada da biblioteca PS2Keyboard, originalmente disponibilizada por Christian Weichel e posteriormente modificada por Paul Stoffregen e outros colaboradores.

A adaptação foi necessária para que o *software* embarcado pudesse identificar as teclas F1, F3 e F5 e associá-las a funcionalidades específicas do equipamento.

Na implementação utilizada no protótipo, o programa reconhece os seguintes códigos:

| Tecla | Código | Função |
|---|---:|---|
| F1 | 1 | Cadastro de medicamentos |
| F3 | 2 | Ajuste de data e hora |
| F5 | 3 | Gerenciamento de medicamentos |

**Importante:** os arquivos modificados da biblioteca PS2Keyboard não estão incluídos neste repositório. Para reproduzir integralmente o funcionamento original do teclado PS/2, é necessário utilizar uma versão adaptada da biblioteca que reconheça as teclas mencionadas e retorne os códigos esperados pelo programa.

A biblioteca original pode ser consultada em:

[PS2Keyboard — Repositório original](https://github.com/PaulStoffregen/PS2Keyboard)

---

## 6. Acesso ao código-fonte completo

A versão final documentada do *software* embarcado está disponível no seguinte arquivo:

**[ACESSAR O CÓDIGO-FONTE COMPLETO DO DISPENSADOR](VersaoFinalDispenserMedicamentoscerto.ino)**

O arquivo contém a programação integral utilizada no desenvolvimento do protótipo, incluindo os 31 blocos explicativos, as funções de controle e as rotinas de interação com os dispositivos eletrônicos.

O código é disponibilizado para consulta técnica e compreensão da implementação apresentada no Trabalho de Conclusão de Curso.

---

## 7. Alimentação elétrica e autonomia

O equipamento utiliza um *power bank* Pineng PN-951, com capacidade nominal de 10.000 mAh, tensão nominal interna de 3,7 V e energia nominal de 37 Wh.

O ensaio experimental de descarga apresentou os seguintes resultados:

| Parâmetro | Valor |
|---|---:|
| Capacidade nominal | 10.000 mAh |
| Energia nominal interna | 37 Wh |
| Tensão nominal de saída USB | 5 V |
| Autonomia experimental | 23 horas e 28 minutos |
| Corrente média equivalente idealizada | Aproximadamente 315 mA |

O valor de corrente corresponde a uma estimativa teórica em condições ideais, não representando uma medição direta do consumo elétrico do protótipo.

Durante a interrupção da alimentação externa, foi observada uma breve reinicialização do microcontrolador. Portanto, a configuração adotada não caracteriza uma fonte de alimentação ininterrupta.

---

## 8. Finalidade e limitações do equipamento

O dispensador eletrônico de medicamentos foi desenvolvido como recurso auxiliar para organização, gerenciamento e sinalização dos horários de administração de medicamentos.

O equipamento:

- Não realiza a liberação automática dos medicamentos.
- Não verifica a retirada ou ingestão dos medicamentos.
- Não realiza o monitoramento físico do estoque.
- Não substitui as orientações fornecidas por profissionais de saúde.

A indicação de reabastecimento é determinada com base na programação semanal cadastrada pelo usuário.

Os testes realizados concentraram-se na verificação funcional dos componentes eletrônicos e das operações implementadas, não constituindo uma avaliação clínica da contribuição do equipamento para a adesão ao tratamento medicamentoso.

---

## 9. Informações acadêmicas

**Título:** Projeto de um Dispensador Eletrônico de Medicamentos

**Título em inglês:** Design of an electronic medication dispenser

**Autor:** Léo Nicolau Pavan

**Orientador:** Prof. Dr. Andre Luiz Regis Monteiro

**Instituição:** Universidade Tecnológica Federal do Paraná — Campus Campo Mourão

**Curso:** Bacharelado em Engenharia Eletrônica

**Data de aprovação:** 03/12/2026

**Ano:** 2026

---

Desenvolvido por Léo Nicolau Pavan — UTFPR, 2026.
