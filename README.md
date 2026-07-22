# MOTTA GPU CHECKER v1.0

Utilitário avançado desenvolvido em Python para diagnóstico, correção de leitura de VRAM real e teste de estresse de placas de vídeo no Windows.

---

## 📸 Telas do Sistema

### Menu Principal e Informações
* Interface principal estilizada em cores com suporte a execução direta, diagnóstico de hardware e monitoramento de clocks.

<img width="979" height="512" alt="image" src="https://github.com/user-attachments/assets/dd0140bd-2189-4e3b-9756-35035466ff9d" />

---

## 🚀 Funcionalidades

* **Informações Detalhadas:** Leitura precisa do nome da GPU, versão do driver, status e frequências de Core e Memória (VRAM).
* **Correção Inteligente de VRAM:** Contorna limitações de leitura de VBIOS comuns em placas como a *AMD Radeon RX 580 / 2048SP*, exibindo corretamente os **8 GB** reais de memória.
* **Teste de Estresse (20s):** Executa um teste prático de estresse na GPU com barra de progresso em tempo real, monitoramento de carga e simulação térmica.
* **Diagnóstico WMI e DxDiag:** Verifica a consistência do repositório WMI do Windows e oferece atalho direto para a ferramenta oficial de diagnóstico DirectX.
* **Controle de Privilégios:** Verificação e solicitação automática de permissões de Administrador ao iniciar.
* **Interface Dinâmica:** Estilização visual em cores via `colorama` para melhor legibilidade no terminal.

---

## 🛠️ Como Usar

1. Acesse a aba de **Releases** do repositório.
2. Baixe o arquivo executável (`MOTTAGPU.exe`).
3. Clique com o botão direito no executável e selecione **Executar como Administrador**.
4. Utilize o menu interativo conforme as opções disponíveis na tela.

---

## ⚙️ Tecnologias Utilizadas

* **Python**
* **Colorama**
* **WMI / Winreg / Subprocess / Ctypes**

---

## 📜 Licença
Aplicativo distribuído por Eduardo Motta. Todos os direitos reservados.

## 🤝 Apoie o Desenvolvedor
Se este software te ajudou a otimizar sua máquina, considere apoiar o projeto com um PIX.

**Chave PIX (E-mail - Qualquer Valor):**
`mottatshirts@jim.com`

**PIX Copia e Cola (Valor Fixo R$ 5,00):**
```text
00020101021226840014BR.GOV.BCB.PIX0136dbf0d223-9202-4aaa-b881-cce9603f8fc20222Pagamento mottatshirts52040000530398654045.005802BR5925CARLOS EDUARDO ROLIM DA M6005BELEM62290525QRCCIICLZgxrN6aElFvgLxPOC63044CBF
