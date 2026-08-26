# CRONOGRAMA: CONFIGURADOR DE TRIBUTOS (FISA170)
## Prazo: 2 Meses (40 dias úteis)

---

## 📅 SEMANA 1: ANÁLISE E PLANEJAMENTO

### Objetivos:
- Entender a operação fiscal do cliente
- Mapear CFOPs, UFs e operações
- Avaliar configurações atuais

### Atividades:
| Atividade | Responsável | Tempo |
|----------|-------------|-------|
| Reunião de Kick-off | Técnico TOTVS | 2h |
| Levantamento de CFOPs | Consultor Fiscal | 1 dia |
| Levantamento de UFs | Consultor Fiscal | 1 dia |
| Análise de configurações atuais | Analista TOTVS | 2 dias |

### Entregáveis:
- [ ] Documento de requisitos
- [ ] Lista de CFOPs utilizados
- [ ] Mapa de operações por UF

---

## 📅 SEMANA 2: CONFIGURAÇÃO BÁSICA

### Rotinas do Configurador:
| Rotina | Programa | Descrição |
|--------|----------|-----------|
| Perfil de Operação | FISA165 | Perfis de CFOPs |
| Perfil de Origem/Destino | FISA163 | UFs origem/destino |
| Perfil de Produto | FISA166 | Classificação produtos |
| Perfil de Participante | FISA164 | Clientes/Fornecedores |

### Atividades:
- Cadastrar 5-10 perfis de operação
- Cadastrar perfis por UF
- Configurar perfis de participantes

### Entregáveis:
- [ ] Perfis de operação configurados
- [ ] Perfis de UF configurados

---

## 📅 SEMANA 3: TRIBUTOS E REGRAS BÁSICAS

### Rotinas do Configurador:
| Rotina | Programa | Descrição |
|--------|----------|-----------|
| Tributos | FISA168 | Cadastro de tributos |
| Unidade Ref. Fiscal | FISA167 | URF |
| Tabela Progressiva | FISA160A | IRRF |
| Regras por NCM | FISA160B | Por NCM |

### Atividades:
- Cadastrar tributos (ICMS, IPI, PIS, COFINS, etc)
- Configurar URF
- Cadastrar tabela progressiva

### Entregáveis:
- [ ] Tributos cadastrados
- [ ] URF configurada
- [ ] Tabela progressiva IRRF

---

## 📅 SEMANA 4: REGRAS DE CÁLCULO

### Rotinas do Configurador:
| Rotina | Programa | Descrição |
|--------|----------|-----------|
| Base de Cálculo | FISA161 | F27 |
| Alíquota | FISA162 | F28 |
| Escrituração | FISA160J | F29 |
| CST | FISA160I | Cód. Sit. Trib. |

### Atividades:
- Configurar 20-50 regras de base de cálculo
- Configurar alíquotas por UF
- Cadastrar CSTs

### Entregáveis:
- [ ] Regras de base configuradas
- [ ] Alíquotas configuradas
- [ ] CSTs cadastrados

---

## 📅 SEMANA 5: REGRAS DE CÁLCULO DOCUMENTOS

### Rotinas do Configurador:
| Rotina | Programa | Descrição |
|--------|----------|-----------|
| Regra de Cálculo | FISA160 | F2B - Consolida tudo |
| Código de Receita | FISA160M | Receita |

### Atividades:
- Criar regras de cálculo (vincular base + alíquota)
- Configurar perfil de operação x tributo
- Cadastrar códigos de receita

### Entregáveis:
- [ ] 30-50 regras de cálculo configuradas
- [ ] Vínculos feitos

---

## 📅 SEMANA 6: TESTES E VALIDAÇÃO

### Atividades:
| Teste | Descrição |
|-------|-----------|
| NF Entrada | Compras estaduais e interestaduais |
| NF Saída | Vendas estaduais e interestaduais |
| Devolução | Entrada e saída de devolução |
| Simples Nacional | Clientes optantes |
| Substituição Tributária | Produtos com ST |

### Validações:
- [ ] ICMS próprio correto
- [ ] ICMS ST correto
- [ ] DIFAL calculado
- [ ] IPI calculado
- [ ] PIS/COFINS calculados

---

## 📅 SEMANA 7: HOMOLOGAÇÃO

### Atividades:
1. Testes completos em homologação
2. Treinamento da equipe fiscal (4h)
3. Correção de pendências
4. Aprovação formal do cliente

### Entregáveis:
- [ ] Relatório de testes
- [ ] Lista de ajustes
- [ ] Termo de aprovação

---

## 📅 SEMANA 8: IMPLANTAÇÃO

### Atividades:
1. Migração para produção
2. Desativar TES legado
3. Monitoramento (1 semana)
4. Encerramento do projeto

### Entregáveis:
- [ ] Configurações em produção
- [ ] Documentação entregue
- [ ] Relatório final

---

## 📊 RESUMO DO CRONOGRAMA

| Fase | Semana | Dias | Status |
|------|--------|------|--------|
| Análise e Planejamento | 1 | 1-5 | ⬜ |
| Configuração Básica | 2 | 6-10 | ⬜ |
| Tributos e Regras | 3 | 11-15 | ⬜ |
| Regras de Cálculo | 4 | 16-20 | ⬜ |
| Regras Docs Fiscais | 5 | 21-25 | ⬜ |
| Testes | 6 | 26-30 | ⬜ |
| Homologação | 7 | 31-35 | ⬜ |
| Implantação | 8 | 36-40 | ⬜ |

---

## 📞 CONTATOS DO PROJETO

| Papel | Nome | Email | Telefone |
|-------|------|-------|----------|
| Gerente do Projeto | | | |
| Consultor TOTVS | | | |
| Consultor Fiscal | | | |
| Analista TOTVS | | | |

---

## 📝 DOCUMENTAÇÃO ENTREGUE

1. [ ] Documento de Requisitos
2. [ ] Manual do Configurador de Tributos
3. [ ] Relatório de Testes
4. [ ] Termo de Aceitação
5. [ ] Relatório Final do Projeto

---

## ⚠️ RISCOS IDENTIFICADOS

| Risco | Probabilidade | Impacto | Mitigação |
|-------|---------------|---------|-----------|
| Atraso em homologação | Média | Alto | Buffer de 1 semana |
| Falta de clareza nos requisitos | Média | Médio | Reunião semanal |
| Alteração de legislação | Baixa | Alto | Monitoramento |

---

## ✅ CRITÉRIOS DE ACEITE

1. Todas as notas fiscais calculando corretamente
2. Zero erros em ambiente de produção
3. Equipe treinada e apta
4. Documentação entregue
5. Assinatura do termo de aceite

---

**Data de Criação:** 
**Versão:** 1.0
**Autor:** 
