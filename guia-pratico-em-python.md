# Sincronização entre Threads em Python

**Disciplina:** Sistemas Operacionais | IFPE Campus Recife | Prof. Tiago Falcão
**Referencia:** Tanenbaum, Sistemas Operacionais Modernos, 5a ed., Cap. 2.4
**Linguagem:** Python 3 | **Sistema:** Windows | **Contexto:** Sistema bancário com saques simultâneos
**GRUPO**: Fabio Macedo, Júlio Cesar, Mattheeus Dantas

---

## Pré-requisitos

Ter o Python instalado. Para verificar, abra o CMD ou PowerShell e digite:

```
python --version
```

Se retornar a versão, esta pronto. Se não tiver instalado, baixe em https://python.org e marque a opção **"Add Python to PATH"** durante a instalação.

---

## Como criar e rodar os arquivos

No Windows nao existe o comando `cat` do Linux. A forma mais simples e:

1. Abra o **VSCode** (ou qualquer editor de texto)
2. Crie um arquivo novo com o nome indicado em cada etapa
3. Cole o codigo dentro e salve
4. Abra o terminal do VSCode na mesma pasta (`Terminal > New Terminal`)
5. Execute com:

```
python nome_do_arquivo.py
```

---

## Contexto

Um banco tem uma conta com saldo compartilhado. Vários clientes (threads) chegam ao mesmo tempo e tentam fazer saques. Sem nenhum controle, vários clientes leem o mesmo saldo desatualizado e o banco "perde dinheiro". Com `Lock` (mutex) e `Semaphore` o problema e resolvido.

---

## Etapa 1: A condição de corrida

### O que vai acontecer

4 clientes tentam sacar R$ 200 ao mesmo tempo de uma conta com R$ 1.000. O saldo esperado no final e R$ 200. Mas como não há nenhuma proteção, todos leem o mesmo saldo de R$ 1.000 antes de qualquer um escrever de volta. Todos subtraem 200 do mesmo valor e o saldo final fica R$ 800, como se só um cliente tivesse sacado.

A operação de saque tem 3 passos separados:

```
1. LE  o saldo atual para uma variavel local
2. CALCULA o novo saldo localmente
3. ESCREVE o novo saldo de volta na conta
```

O `time.sleep(0.05)` entre os passos 1 e 3 abre a janela de tempo para que outra thread entre e leia o valor desatualizado, garantindo que o bug apareca.

### Criar o arquivo: `01_condicao_corrida.py`

```python
import threading
import time

saldo = 1000  # conta compartilhada sem nenhuma protecao

def sacar(cliente, valor):
    global saldo
    print(f"[{cliente}] leu o saldo: R$ {saldo}")
    temp = saldo           # PASSO 1: le o saldo atual
    time.sleep(0.05)       # simula processamento (abre a janela pra corrida)
    temp = temp - valor    # PASSO 2: calcula novo saldo localmente
    saldo = temp           # PASSO 3: escreve de volta
    print(f"[{cliente}] sacou R$ {valor} | saldo agora: R$ {saldo}")

clientes = [
    ("Cliente A", 200),
    ("Cliente B", 200),
    ("Cliente C", 200),
    ("Cliente D", 200),
]

threads = [threading.Thread(target=sacar, args=(nome, valor)) for nome, valor in clientes]

print(f"Saldo inicial: R$ {saldo}")
print(f"4 clientes vao sacar R$ 200 cada um ao mesmo tempo...\n")

for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"\n--- RESULTADO ---")
print(f"Saldo esperado : R$ 200  (1000 - 4x200)")
print(f"Saldo obtido   : R$ {saldo}")
print(f"Diferenca      : R$ {saldo - 200}  (deveria ser 0)")
```

### Executar

```
python 01_condicao_corrida.py
```

### Saida esperada

```
Saldo inicial: R$ 1000
4 clientes vao sacar R$ 200 cada um ao mesmo tempo...

[Cliente A] leu o saldo: R$ 1000
[Cliente B] leu o saldo: R$ 1000
[Cliente C] leu o saldo: R$ 1000
[Cliente D] leu o saldo: R$ 1000
[Cliente A] sacou R$ 200 | saldo agora: R$ 800
[Cliente B] sacou R$ 200 | saldo agora: R$ 800
[Cliente C] sacou R$ 200 | saldo agora: R$ 800
[Cliente D] sacou R$ 200 | saldo agora: R$ 800

--- RESULTADO ---
Saldo esperado : R$ 200  (1000 - 4x200)
Saldo obtido   : R$ 800
Diferenca      : R$ 600  (deveria ser 0)
```

> **Por que?** Todos os 4 clientes leram o saldo antes de qualquer um terminar de escrever de volta. Todos viram R$ 1.000, todos subtraíram 200 e todos escreveram 800. O banco perdeu R$ 600 de controle. O `time.sleep()` simula o tempo de processamento real e garante que o bug apareça de forma consistente.

---

## Etapa 2: Corrigindo com Lock (mutex)

### O que vai acontecer

O mesmo problema da Etapa 1, agora com `threading.Lock`. Em Python, `Lock` e o equivalente direto do `pthread_mutex` do C. O bloco `with lock:` funciona como a regiao critica protegida: so uma thread por vez pode estar dentro. As outras ficam bloqueadas ate o lock ser liberado automaticamente ao sair do bloco.

### Criar o arquivo: `02_lock_corrigido.py`

```python
import threading
import time

saldo = 1000
lock = threading.Lock()  # equivalente ao mutex em Python

def sacar(cliente, valor):
    global saldo
    with lock:  # equivalente ao mutex_lock / mutex_unlock
        print(f"[{cliente}] leu o saldo: R$ {saldo}")
        temp = saldo
        time.sleep(0.05)       # mesmo delay de antes, mas agora protegido
        temp = temp - valor
        saldo = temp
        print(f"[{cliente}] sacou R$ {valor} | saldo agora: R$ {saldo}")

clientes = [
    ("Cliente A", 200),
    ("Cliente B", 200),
    ("Cliente C", 200),
    ("Cliente D", 200),
]

threads = [threading.Thread(target=sacar, args=(nome, valor)) for nome, valor in clientes]

print(f"Saldo inicial: R$ {saldo}")
print(f"4 clientes vao sacar R$ 200 cada um (com lock)...\n")

for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"\n--- RESULTADO ---")
print(f"Saldo esperado : R$ 200  (1000 - 4x200)")
print(f"Saldo obtido   : R$ {saldo}")
print(f"Diferenca      : R$ {saldo - 200}  (deveria ser 0)")
```

### Executar

```
python 02_lock_corrigido.py
```

### Saida esperada

```
Saldo inicial: R$ 1000
4 clientes vao sacar R$ 200 cada um (com lock)...

[Cliente A] leu o saldo: R$ 1000
[Cliente A] sacou R$ 200 | saldo agora: R$ 800
[Cliente B] leu o saldo: R$ 800
[Cliente B] sacou R$ 200 | saldo agora: R$ 600
[Cliente C] leu o saldo: R$ 600
[Cliente C] sacou R$ 200 | saldo agora: R$ 400
[Cliente D] leu o saldo: R$ 400
[Cliente D] sacou R$ 200 | saldo agora: R$ 200

--- RESULTADO ---
Saldo esperado : R$ 200  (1000 - 4x200)
Saldo obtido   : R$ 200
Diferenca      : R$ 0  (deveria ser 0)
```

> **Por que funciona?** O `with lock:` garante que so uma thread por vez execute o bloco de saque inteiro. Quando Cliente B tenta entrar, ve o lock ocupado pelo Cliente A e fica bloqueado. So entra depois que A terminar e o lock for liberado automaticamente. Cada cliente le o saldo atualizado pelo anterior e o resultado e sempre correto.

---

## Etapa 3: Caixas eletronicos com Semaphore

### O que vai acontecer

6 clientes chegam ao banco ao mesmo tempo, mas so ha **2 caixas eletronicos** disponiveis. Os outros 4 precisam esperar ate um caixa ficar livre. O `Semaphore(2)` controla quantos clientes podem estar no caixa simultaneamente. O `Lock` dentro protege o saldo durante cada operacao.

| Mecanismo | Papel neste programa |
|---|---|
| `threading.Semaphore(2)` | Limita a 2 o numero de clientes no caixa ao mesmo tempo |
| `threading.Lock()` | Protege o saldo contra acesso simultaneo dentro do caixa |

### Criar o arquivo: `03_caixas_semaforo.py`

```python
import threading
import time

TOTAL_CAIXAS = 2   # so 2 caixas eletronicos disponiveis para 6 clientes

saldo = 3000
semaforo_caixas = threading.Semaphore(TOTAL_CAIXAS)
lock_saldo = threading.Lock()

def usar_caixa(cliente, valor):
    global saldo
    print(f"[{cliente}] chegou ao banco, aguardando caixa disponivel...")

    with semaforo_caixas:                   # bloqueia se os 2 caixas estiverem ocupados
        print(f"[{cliente}] >> entrou no caixa")
        time.sleep(0.1)                     # simula tempo da operacao no caixa

        with lock_saldo:                    # protege o saldo enquanto opera
            print(f"[{cliente}]    saldo antes do saque: R$ {saldo}")
            saldo -= valor
            print(f"[{cliente}]    sacou R$ {valor} | saldo agora: R$ {saldo}")

    print(f"[{cliente}] liberou o caixa")

clientes = [
    ("Cliente A", 300),
    ("Cliente B", 300),
    ("Cliente C", 300),
    ("Cliente D", 300),
    ("Cliente E", 300),
    ("Cliente F", 300),
]

threads = [threading.Thread(target=usar_caixa, args=(nome, valor)) for nome, valor in clientes]

print(f"Banco com {TOTAL_CAIXAS} caixas disponiveis | {len(clientes)} clientes chegando ao mesmo tempo")
print(f"Saldo inicial: R$ {saldo}\n")

for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"\n--- RESULTADO ---")
print(f"Saldo esperado : R$ 1200  (3000 - 6x300)")
print(f"Saldo obtido   : R$ {saldo}")
print(f"Diferenca      : R$ {saldo - 1200}  (deveria ser 0)")
```

### Executar

```
python 03_caixas_semaforo.py
```

### Saida esperada

```
Banco com 2 caixas disponiveis | 6 clientes chegando ao mesmo tempo
Saldo inicial: R$ 3000

[Cliente A] chegou ao banco, aguardando caixa disponivel...
[Cliente A] >> entrou no caixa
[Cliente B] chegou ao banco, aguardando caixa disponivel...
[Cliente B] >> entrou no caixa
[Cliente C] chegou ao banco, aguardando caixa disponivel...
[Cliente D] chegou ao banco, aguardando caixa disponivel...
[Cliente E] chegou ao banco, aguardando caixa disponivel...
[Cliente F] chegou ao banco, aguardando caixa disponivel...
[Cliente A]    saldo antes do saque: R$ 3000
[Cliente A]    sacou R$ 300 | saldo agora: R$ 2700
[Cliente A] liberou o caixa
[Cliente C] >> entrou no caixa
[Cliente B]    saldo antes do saque: R$ 2700
[Cliente B]    sacou R$ 300 | saldo agora: R$ 2400
[Cliente B] liberou o caixa
[Cliente D] >> entrou no caixa
...

--- RESULTADO ---
Saldo esperado : R$ 1200  (3000 - 6x300)
Saldo obtido   : R$ 1200
Diferenca      : R$ 0  (deveria ser 0)
```

Repare: clientes C, D, E e F ficam na fila enquanto A e B estão no caixa. Quando um libera, o próximo entra automaticamente.

> **Por que funciona?** O `Semaphore(2)` começa com valor 2. Cada `with semaforo_caixas:` decrementa esse valor. Quando chega em 0 (2 caixas ocupados), os próximos clientes ficam bloqueados. Quando um cliente sai do bloco `with`, o semáforo e incrementado automaticamente e o próximo da fila e acordado. O `lock_saldo` dentro garante que mesmo os 2 clientes simultâneos no caixa não se atrapalhem na hora de atualizar o saldo.

---

## Comparativo com C

| C (trabalho anterior, Linux) | Python (este trabalho, Windows) |
|---|---|
| `pthread_mutex_t` + `pthread_mutex_lock` | `threading.Lock()` + `with lock:` |
| `sem_t` + `sem_wait` / `sem_post` | `threading.Semaphore(n)` + `with semaforo:` |
| `sched_yield()` pra forcar a corrida | `time.sleep()` pra forcar a corrida |
| `gcc -pthread arquivo.c -o saida` | `python arquivo.py` |
| Gerenciamento manual de lock/unlock | `with` libera automaticamente ao sair do bloco |

O conceito e identico nas duas linguagens. Python abstrai mais a sintaxe e roda direto no Windows sem precisar instalar nada alem do Python.

---

## Experimentos extras

**A: Mudar o numero de caixas**
Em `03_caixas_semaforo.py`, mude `TOTAL_CAIXAS` de 2 para 1. Agora so um cliente por vez usa o caixa. O que muda na saida?

**B: Todos os caixas livres**
Mude para `TOTAL_CAIXAS = 6`. Com 6 caixas para 6 clientes, todos entram ao mesmo tempo. O `lock_saldo` ainda e necessario? Por que?

**C: Tirar o time.sleep da Etapa 1**
Remova o `time.sleep(0.05)` de `01_condicao_corrida.py` e rode varias vezes. O bug ainda aparece toda vez? Por que sem o sleep ele some mais facilmente do que o bug em C sem o sched_yield?
