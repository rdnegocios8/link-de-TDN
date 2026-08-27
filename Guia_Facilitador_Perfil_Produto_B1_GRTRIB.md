# Guia do zero: Perfil de Produto pelo Facilitador (B1_GRTRIB = 001)

**Rotina:** FISA170 → Perfil de Produto (FISA166)  
**Objetivo:** subir em lote todos os produtos do **Grupo de Tributação 001** para o perfil.  
**Filtro que funciona neste ambiente:**

| Campo | Título | Operador | Conteúdo |
|-------|--------|----------|----------|
| `B1_GRTRIB` | Grupo Trib. | **Igual a** | `"001 "` (001 + 1 espaço) |

> Por que o espaço? `B1_GRTRIB` é **Caracter**. O Protheus grava com `PadR`.  
> Se o tamanho no SX3 for **4**, o valor real no banco é `"001 "` e **não** `"001"`.  
> `Igual a "001"` não encontra ninguém. É o motivo clássico de “botei e não subiu nada”.

---

## 0. Antes de abrir o Facilitador (confere em 2 minutos)

### 0.1 Existe produto com grupo 001?

Cadastro de Produto (MATA010) → um item conhecido → aba Impostos → **Grupo Trib.**  
Tem que estar `001` (tabela SX5, chave `21`).

Se o campo estiver vazio no produto, o Facilitador **não tem o que subir**.

### 0.2 Qual o tamanho real do campo?

SIGACFG → Dicionário → Campos (SX3) → tabela **SB1** → campo **B1_GRTRIB**

| Tamanho SX3 | Conteúdo no filtro **Igual a** |
|-------------|--------------------------------|
| 4 | `"001 "` (três dígitos + 1 espaço) |
| 6 | `"001   "` (três dígitos + 3 espaços) |

Neste guia usamos **tamanho 4** → `"001 "`.

### 0.3 Produto bloqueado não sobe

O Facilitador **não retorna cadastro bloqueado** (`B1_MSBLQL = 1`).  
Se o item está bloqueado, libere ou cadastre na mão no grid do perfil.

Consulta rápida (troque `010` pela empresa):

```sql
SELECT
    B1_FILIAL,
    B1_COD,
    B1_DESC,
    B1_GRTRIB,
    LEN(RTRIM(B1_GRTRIB)) AS TAM_TRIM,
    LEN(B1_GRTRIB)        AS TAM_CAMPO,
    B1_MSBLQL,
    B1_ORIGEM
FROM SB1010
WHERE D_E_L_E_T_ = ' '
  AND B1_GRTRIB LIKE '001%'
```

Anote: quantos registros, se `B1_MSBLQL` está 1, e se `TAM_CAMPO` é 4 ou 6.

---

## 1. Abrir o Configurador de Tributos

1. Módulo **Livros Fiscais (SIGAFIS)**
2. Menu **Atualizações → Facilitadores → Configurador de Tributos** (`FISA170`)
3. Pasta **Perfis**
4. **Perfil de Produto** (`FISA166`)

---

## 2. Criar o perfil (se ainda não existe)

1. **Incluir**
2. Preencha:
   - **Código** do perfil (único)
   - **Descrição** — exemplo: `PRODUTOS GRUPO TRIB 001`
3. **Origens:** na inclusão o sistema carrega **todas** as origens (0 a 8).  
   Fique só com as origens da operação. Linha indesejada → **Delete**.
4. **Confirme** o cabeçalho do perfil (ainda sem produto no grid está ok).  
   Produto entra pelo Facilitador no passo 3.

> A Regra de Cálculo usa a origem da **linha do documento** (pedido/NF), não só a do SB1.  
> Origem errada no perfil = regra não enquadra.

---

## 3. Facilitador — do zero, na ordem certa

Dá para entrar de dois jeitos. Use o **A** (mais seguro).

### A) De dentro do perfil (recomendado)

1. Posicione no perfil `PRODUTOS GRUPO TRIB 001`
2. **Alterar** (abre o cadastro)
3. **Outras Ações → Facilitador**
4. Ação: **Adicionar** (não use Remover nesta carga)

### B) Da tela inicial do Perfil de Produto

1. **Outras Ações → Facilitador**
2. Marque **o perfil destino** (se não marcar, não sobe em lugar nenhum)
3. Ação: **Adicionar**

---

## 4. Montar o filtro (é aqui que “não sobe nada”)

Na tela de filtro da SB1:

1. **Inserir / Adicionar expressão**
2. Preencha **exatamente**:

```
Campo:     B1_GRTRIB
Título:    Grupo Trib.
Operador:  Igual a
Conteúdo:  001<espaço>
```

Na expressão AdvPL tem que ficar:

```advpl
B1_GRTRIB == "001 "
```

3. **OK** no filtro.
4. O Facilitador lista os produtos encontrados.

### Se a lista vier vazia

Tente nesta ordem, **sem misturar** com o filtro anterior (apague a expressão e refaça):

| Tentativa | Operador | Conteúdo | Expressão gerada |
|-----------|----------|----------|------------------|
| 1 | Igual a | `001 ` (com 1 espaço) | `B1_GRTRIB == "001 "` |
| 2 | Igual a | `001   ` (com 3 espaços) | `B1_GRTRIB == "001   "` — SX3 tamanho 6 |
| 3 | Contém | `001` | `"001" $ B1_GRTRIB` |
| 4 | Começa com | `001` | `B1_GRTRIB = "001"` (começo, ignora padding) |

**Não use** `Igual a` + `001` sem espaço. Em AdvPL:

```
"001"  == "001 "    → .F.   // não sobe nada
"001 " == "001 "    → .T.   // sobe
```

Outras causas de lista vazia:

- Produtos com `B1_GRTRIB` em branco (grupo só existe na SX5, não foi gravado no SB1)
- Todos os itens do grupo 001 estão **bloqueados**
- Filial / compartilhamento da SB1 diferente da filial logada
- Filtro antigo ainda ativo (limpe e monte de novo)

---

## 5. Subir os produtos no perfil

1. Confira a quantidade da lista com a query do passo 0.3
2. Confirme a **adição**
3. Volte para o grid **Produtos** do perfil
4. Tem que aparecer `B1_COD` de cada item do grupo 001
5. **Confirmar / Salvar** o perfil

Produto **não pode repetir** no mesmo perfil. Se já estava, o Facilitador ignora o duplicado.

---

## 6. Conferência final (obrigatória)

No próprio Perfil de Produto:

- [ ] Grid de produtos com itens (não só origens)
- [ ] Origens corretas para a operação
- [ ] Nenhum produto de outro grupo (002, 003…)
- [ ] Perfil **salvo** (não só filtrado)

Amarração depois (não é deste passo, mas a regra só calcula com os 4 perfis):

- Perfil de Operação (CFOP)
- Perfil de Participante (cliente/fornecedor)
- Perfil de Origem/Destino (UF)
- **Regra de Cálculo – Documentos Fiscais** (`FISA160`) vinculando os 4 + tributo

---

## 7. Remover em lote (se subiu errado)

Mesmo caminho:

1. Outras Ações → Facilitador
2. Ação: **Remover**
3. Mesmo filtro: `B1_GRTRIB` → Igual a → `"001 "`
4. Confirma a remoção
5. Salva o perfil

Aí refaz o **Adicionar** do passo 3.

---

## 8. “Atualização efetuada com sucesso” + “Não atualizado” (SCRDQSB0.log)

Esse par de mensagens **não gravou**. O que vale é a segunda:

```
003313  - SERV MINUTA PORTO
--> Atualização efetuada com sucesso.
--> Não atualizado, verificar observação deste registro no arquivo SCRDQSB0.log
    criado no diretório STARTPATH (SYSTEM ou SIGAADV).
```

E o filtro na tela ficou assim:

```
B1_GRTRIB Campo: Grupo Trib. / B1_GRTRIB Campo: Grupo Trib. /
```

**Campo duplicado.** O Facilitador montou `B1_GRTRIB` **duas vezes**. Uma linha sem conteúdo (ou com valor diferente) anula a outra. O ExecAuto processa o item, diz “sucesso” na leitura e **não atualiza** o perfil.

### 8.1 Abrir o log (a observação real está lá)

No servidor do Protheus, pasta do `StartPath` do `appserver.ini`:

```
Protheus_Data\system\SCRDQSB0.log
```

ou

```
Protheus_Data\sigaadv\SCRDQSB0.log
```

Abra no Bloco de Notas e busque `003313`. A linha de observação é o motivo (já existe no perfil, RecLock, help de campo, filial, produto bloqueado, campo em branco no segundo filtro, etc.).

### 8.2 Refazer o filtro — uma linha só

1. No Facilitador, **limpe / exclua todas** as expressões.
2. Inclua **uma única** linha:

```
B1_GRTRIB  |  Grupo Trib.  |  Igual a  |  "001 "
```

3. Confira a expressão gerada. Tem que ser **só isto**, sem segundo `B1_GRTRIB`:

```advpl
B1_GRTRIB == "001 "
```

Se aparecer `B1_GRTRIB == "001 " .AND. B1_GRTRIB == "001 "` ou `.AND. B1_GRTRIB == ""`, apague e monte de novo.

4. Ação: **Adicionar** (não Remover).
5. Confirme. Abra o perfil e veja se `003313` está no grid de produtos.

### 8.3 Conferir o produto 003313 na mão

Cadastro de Produto (`MATA010`) → código **003313** (`SERV MINUTA PORTO`):

- [ ] `B1_GRTRIB` = 001 (aba Impostos)
- [ ] `B1_MSBLQL` ≠ 1 (não bloqueado)
- [ ] Produto **ainda não** está no grid daquele perfil (se já estiver, o Facilitador não atualiza de novo)

Se o 003313 estiver ok no SB1 e o log falar que já existe, o item **já subiu** — ignore o “Não atualizado” daquele código e olhe os outros.

---

## Links TDN / Central

- [Como utilizar o Facilitador no perfil de produtos e participante](https://centraldeatendimento.totvs.com/hc/pt-br/articles/34824467940247-Cross-Segmento-TOTVS-Backoffice-Linha-Protheus-FIS-FISA170-Como-utilizar-o-Facilitador-de-cadastro-no-perfil-de-produtos-e-participante-no-Configurador-de-Tributos)
- [CFGTRIB – Cadastro de Perfis – Boas Práticas](https://tdn.totvs.com/pages/viewpage.action?pageId=825324831)
- [CFGTRIB – Configurador de Tributos](https://tdn.totvs.com/display/PROT/CFGTRIB+-+Configurador+de+Tributos)
- [Como bloquear um produto (Facilitador ignora bloqueado)](https://centraldeatendimento.totvs.com/hc/pt-br/articles/1500003255781-Cross-Segmento-Backoffice-Linha-Protheus-SIGAEST-Como-bloquear-um-produto-no-Protheus)

---

**Resumo de tela (copie na hora de filtrar):**

```
B1_GRTRIB  |  Grupo Trib.  |  Igual a  |  "001 "
```
