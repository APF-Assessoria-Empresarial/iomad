# Customizações EAD SaaS - IOMAD

Este é o fork customizado do IOMAD para o projeto EAD SaaS.

## 📋 Estrutura de Branches

- **customizacoes**: Branch principal com todas as customizações (USE ESTA!)
- **IOMAD_500_STABLE**: Branch original do IOMAD (não modificar)

## 🔄 Atualizar do IOMAD Oficial

```bash
# Buscar atualizações
git fetch upstream

# Merge das atualizações
git checkout customizacoes
git merge upstream/IOMAD_500_STABLE

# Resolver conflitos se houver
# Testar localmente
# Push para o fork
git push origin customizacoes
```

## 🎨 Customizações Implementadas

### Temas
- [ ] Tema personalizado EAD SaaS

### Plugins
- [ ] Plugin de integração com sistema de pagamento
- [ ] Plugin de relatórios customizados

### Configurações
- [ ] Configurações de multi-tenancy
- [ ] Integrações com APIs externas

## 📝 Notas de Desenvolvimento

- Sempre trabalhe na branch `customizacoes`
- Documente todas as alterações neste arquivo
- Teste localmente antes de fazer push
- Mantenha sincronizado com upstream regularmente

## 🚀 Deploy

As alterações nesta branch são automaticamente deployadas para produção via GitHub Actions quando há push para `main` do repositório principal.

---

**Última atualização:** 2025-12-11
**Versão IOMAD base:** 5.0.4
