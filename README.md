# ☁️ AWS — Segurança e Identidade na Nuvem

Trabalho acadêmico — disciplina de **Computação em Nuvem** — ADS 3º Período  
Professor: Heber Castro | Centro Universitário Moura Lacerda | Junho 2026

**Grupo 01:** Andreza C A Elias · Gabriel Pereira · Otávio Coimbra · Filipe J da Silva

## 📋 Sobre o Projeto
Pesquisa e apresentação sobre Segurança e Identidade na AWS com análise de caso real (Capital One, 2019).

## 📚 Temas Abordados
- Modelo de Responsabilidade Compartilhada
- Tríade CID (Confidencialidade, Integridade, Disponibilidade)
- Modelo Zero Trust e Princípio do Menor Privilégio
- AWS IAM, MFA, KMS, GuardDuty, CloudTrail, Shield, WAF
- LGPD aplicada à nuvem

## 🔍 Caso Real — Capital One (2019)
| Item | Dado |
|------|------|
| Dados expostos | 106 milhões de clientes |
| Prejuízo total | ~US$ 300 milhões |
| Causa raiz | Falhas de configuração IAM + ausência de monitoramento |
| Lição principal | 95% das falhas em nuvem são por erro humano |

## 📁 Arquivos
| Arquivo | Descrição |
|--------|-----------|
| `Relatorio_Seguranca_AWS.pdf` | Relatório completo (17 páginas) |
| `Apresentacao_Seguranca_AWS.pdf` | Slides da apresentação (12 slides) |

## 🔑 Principais Aprendizados
1. Princípio do Menor Privilégio — nunca conceder mais acesso que o necessário
2. MFA bloqueia 99%+ dos ataques automatizados
3. CloudTrail + GuardDuty = monitoramento eficaz
4. Segurança é responsabilidade compartilhada — AWS protege a infraestrutura, cliente protege dados e configurações
