# TEFWAY DTEF Basic Tests

Este repositório reúne exemplos e testes básicos para integrar aplicações com o TEF (Transferência Eletrônica de Fundos) usando a biblioteca nativa **DPOSDRV** (D-TEF) via FFI (Node.js) ou C++ (Poco WebSocket).

---

## 1. Para leigos: o que é este projeto e para que serve

Imagine que você tem uma loja ou um sistema de ponto de venda (PDV) e precisa aceitar pagamentos por cartão de débito, crédito, voucher ou QR Code. Esse processo — enviar dados de transação ao pinpad, exibir menus e comprovantes — é feito por protocolos e bibliotecas específicas.

O **TEFWAY DTEF Basic Tests** é um conjunto de exemplos e testes que mostram, de forma prática, como:

* **Inicializar** a comunicação com o pinpad (terminal de pagamento).
* **Enviar** solicitações de transações (débito, crédito, voucher, QR Code).
* **Receber** respostas, comprovantes e logs de transação.
* **Tratar** mensagens de display, alertas e operações de cancelamento.

Com isso, qualquer desenvolvedor ou equipe de TI pode usar esses exemplos como ponto de partida para criar seu próprio software de pagamento.

---

## 2. Para desenvolvedores: detalhes técnicos

### Estrutura do projeto

```
tefway-dtef-basic-tests/
├── client.js                # Cliente de teste em Node.js (WebSocket + readline)
├── integracao_dtef.js       # Classe Node.js (ffi-napi) que encapsula chamadas à libDPOSDRV.so
├── main.js                  # Servidor WebSocket em Node.js usando ClasseIntegracao
├── main2.js                 # Versão alternativa do servidor WebSocket em Node.js
├── package.json             # Dependências e scripts Node.js
├── CMakeLists.txt           # Configuração CMake para o servidor C++ (Poco)
├── src/                     # Código-fonte C++ (Poco WebSocket + integração)
│   ├── CallOnDtor.hpp       # Utility RAII para callbacks
│   ├── mainws.cpp           # Servidor WebSocket C++ completo
│   ├── ParseLog.hpp         # Parser de logs de transação
│   └── stdafx.h             # Headers pré-compilados / includes comuns
├── tests/                   # Testes unitários C++ com GoogleTest
│   ├── CMakeLists.txt       # Configuração de testes C++
│   ├── TesteParseLog.cpp    # Casos de teste do parser de logs
│   └── testNumerais.cpp     # Testes auxiliares de conversão numérica
├── test_std.cpp             # Exemplo de aplicação C++ standalone
└── .github/                 # Workflow de CI (GitHub Actions)
    └── workflows/
        └── Test, Build and Test-main.yml
```

### Implementações disponíveis

1. **Node.js**

   * `integracao_dtef.js`: usa `ffi-napi` e `ref-napi` para chamar funções da `libDPOSDRV.so`.
   * `client.js`: cliente de linha de comando que se conecta ao servidor WebSocket e interage via terminal.
   * `main.js` / `main2.js`: servidores WebSocket que recebem requisições JSON, chamam a integração e reencaminham eventos de callback aos clientes.

2. **C++**

   * **Servidor WebSocket** (`src/mainws.cpp`): usa biblioteca [Poco](https://pocoproject.org/) para criar `HTTPServer` e `WebSocket`. Os callbacks da `ClasseIntegracao` disparam eventos JSON.
   * **Parser de logs** (`src/ParseLog.hpp`): converte string de log binário TLV em objeto JSON.
   * **Exemplo standalone** (`test_std.cpp`): demonstra inicialização, versão, busca de pinpad e transação de débito/crédito em modo console.
   * **Testes unitários** (`tests/`): casos de teste com GoogleTest para garantir conversão correta e robustez do parser.

### Pré-requisitos

* **Node.js** (>= 14) e **npm**
* **Bibliotecas Node**: `ffi-napi`, `ref-napi`, `ws`
* **C++**: compilador C++17, **CMake** (>= 3.5), **Poco** (Foundation, Net, Util, JSON), **GoogleTest** (opcional, para testes)
* **DPOSDRV.so**: biblioteca nativa fornecida pelo fabricante do TEF

### Como executar

**Node.js**:

```bash
# Instale dependências
npm install

# Defina a variável de ambiente para o endpoint WebSocket (opcional)
export WS_URL=ws://meu-servidor:8080

# Inicie o servidor
node main.js

# Em outro terminal, execute o cliente
node client.js
```

**C++**:

```bash
# Gere o build
mkdir build && cd build
cmake ..
make

# Execute o servidor C++
./bin/ws_server

# (Opcional) Execute testes C++ com GoogleTest
ctest --output-on-failure
```

### Contribuição

Fique à vontade para abrir *issues* ou *pull requests* para correções, melhorias ou novos exemplos de integração.

---

> Desenvolvido como base de estudos e testes para integração TEF.
> Use sob sua própria responsabilidade.
