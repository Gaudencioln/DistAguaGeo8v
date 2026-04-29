# DistAgua Lívios - PWA de Vendas V7.0

## 🎯 Visão Geral

O **DistAgua Lívios V7.0** é uma Progressive Web App completa para gerenciamento de vendas de água com suporte a **identificação de distribuidora**, permitindo que múltiplas distribuidoras usem o sistema e seus dados sejam facilmente identificáveis.

A versão 7.0 adiciona um campo "Nome da Distribuidora / Rota" em Configurações que é automaticamente incluído em todas as mensagens Telegram, arquivos JSON de backup e rota, facilitando a organização e análise de dados no futuro Painel do Dono.

## ✨ Principais Características

### Funcionalidades Existentes (V6.0)
- Registro rápido de vendas com baixa automática
- Registro de visitas sem venda com motivo
- Controle de estoque (entrada, saída, inventário)
- Controle financeiro (custos e despesas)
- Gerenciamento de clientes com débito (vale)
- Fechamento de caixa automático
- Backup automático e envio via Telegram
- Mapa interativo com Leaflet
- Geolocalização na venda e visita
- Funcionalidade 100% offline
- PWA instalável

### Novas Funcionalidades (V7.0)
- **Campo "Nome da Distribuidora"** em Configurações
- **Persistência em localStorage** com chave segura
- **Função slugify** para normalizar nomes
- **Identificação em mensagens Telegram** (início da mensagem)
- **Identificação em arquivo geolocalizacao_rota.json**
- **Identificação em arquivo backup completo**
- **Nomes de arquivo com distribuidora** (normalizada)

## 🚀 Como Usar

### Para Vendedor

#### Configurar Nome da Distribuidora (NOVO)
1. Clique em "Configurações"
2. Localize o campo "Nome da Distribuidora / Rota"
3. Digite o nome (ex: "Distribuidora Marco")
4. Clique em "Salvar Nome da Distribuidora"
5. Pronto! Nome será usado em todos os relatórios

#### Registrar Venda (Existente)
1. Clique em "Registrar Venda"
2. Selecione cliente ou crie novo
3. Adicione itens e valores
4. Confirme para registrar

#### Registrar Visita (Existente)
1. Clique em "Registro de Visita"
2. Selecione tipo: Comércio ou Residência
3. Selecione motivo
4. Adicione observação (opcional)
5. Confirme para registrar

### Para Administrador

#### Fechar Dia
1. Clique em "Configurações"
2. Clique em "Fechar Caixa"
3. Sistema gera backup e arquivo de rota
4. **Ambos os arquivos incluem nome da distribuidora**

#### Analisar Arquivos Enviados
1. Receba arquivo via Telegram
2. Abra em editor de texto ou Excel
3. Veja campo `distribuidora` no início do JSON
4. Analise pontos e motivos

## 📊 Estrutura de Dados

### Configuração (localStorage)
```js
localStorage.getItem('aguaLirios_distribuidora_nome')
// Retorna: "Distribuidora Marco"
```

### Mensagem Telegram
```
📍 Distribuidora: Distribuidora Marco
📋 FECHAMENTO DO DIA
Data: 28/04/2026 14:30:00
...
```

### Arquivo geolocalizacao_rota.json
```json
{
  "distribuidora": "Distribuidora Marco",
  "data": "2026-04-28",
  "geradoEm": "2026-04-28T14:30:00.000Z",
  "pontos": [
    {
      "lat": -23.5505,
      "lng": -46.6333,
      "tipo": "comercio",
      "status": "visitado",
      "motivo": "Já tem estoque",
      "observacao": "Voltará em 3 dias",
      "hora": "14:30"
    }
  ]
}
```

### Arquivo backup_completo.json
```json
{
  "distribuidora": "Distribuidora Marco",
  "versao": "v5.4",
  "data": "2026-04-28",
  "geradoEm": "2026-04-28T14:30:00.000Z",
  "produtos": [...],
  "movimentos": [...],
  "custos": [...],
  "resumo": {...}
}
```

### Nomes de Arquivo
```
backup_completo_distribuidora_marco_2026-04-28.json
geolocalizacao_rota_distribuidora_marco_2026-04-28.json
```

## 🔧 Função Slugify

A função `slugifyDistribuidoraNome()` normaliza nomes de distribuidora para uso seguro em nomes de arquivo:

| Entrada | Saída |
|---------|-------|
| Distribuidora Marco | distribuidora_marco |
| Argo Lívios do Mar | argo_livios_do_mar |
| Distribuidora Triângulo | distribuidora_triangulo |
| Vazio | distribuidora_nao_informada |

**Operações:**
- Remove acentos (NFD normalize)
- Converte para minúsculas
- Substitui espaços por underline
- Remove caracteres especiais
- Remove underlines no início/fim

## 🔐 Segurança e Privacidade

- Dados armazenados localmente em localStorage
- Nenhum dado enviado para servidor (exceto Telegram)
- Slugify não expõe dados sensíveis
- Nomes de arquivo seguros para sistemas de arquivos
- Escape HTML para proteção contra XSS

## 📱 Compatibilidade

| Navegador | Desktop | Mobile |
|-----------|---------|--------|
| Chrome | ✅ | ✅ |
| Firefox | ✅ | ✅ |
| Safari | ✅ | ✅ |
| Edge | ✅ | ✅ |
| Opera | ✅ | ✅ |

## 🛠️ Instalação

### Opção 1: GitHub Pages
1. Extraia o ZIP
2. Crie repositório no GitHub
3. Suba arquivos para `main` branch
4. Ative GitHub Pages em Settings
5. Acesse via `https://seu-usuario.github.io/seu-repo`

### Opção 2: Servidor Próprio
1. Extraia o ZIP
2. Configure servidor web (nginx, Apache, etc.)
3. Aponte para pasta do projeto
4. Acesse via HTTPS (obrigatório para PWA)

### Opção 3: Instalação Local
1. Extraia o ZIP
2. Abra `index.html` em navegador moderno
3. Clique em "Instalar" (Chrome/Edge)
4. Acesse como app nativo

## 🔄 Compatibilidade com Versões Anteriores

A V7.0 é 100% compatível com versões anteriores:

- ✅ Dados de V6.0 continuam funcionando
- ✅ Dados de V5.5 continuam funcionando
- ✅ Dados de V5.4 continuam funcionando
- ✅ Se não informado, usa valor padrão
- ✅ Nenhuma regressão

## 📈 Futuro: Painel do Dono

O campo "Nome da Distribuidora" será usado no **Painel do Dono** para:

- Filtrar dados por distribuidora
- Comparar rotas entre distribuidoras
- Ver pontos de todas as distribuidoras juntas
- Identificar sobreposição de rotas
- Evitar uma distribuidora entrando na área da outra
- Análise consolidada de múltiplas operações

## 📝 Notas Importantes

### Slugify é Determinístico
Mesmo nome sempre gera mesmo slug, facilitando identificação:
```
"Distribuidora Marco" → "distribuidora_marco" (sempre)
```

### Valor Padrão
Se não informado, usa: `"Distribuidora não informada"`

### Persistência
O valor é salvo em localStorage (não no IndexedDB), permitindo acesso rápido.

### Sem Regressão
Todas as funcionalidades de V6.0 continuam funcionando 100%.

## 🎨 Interface

### Tela de Configurações (V7.0)
```
┌─────────────────────────────────┐
│ Nome da Distribuidora / Rota     │
├─────────────────────────────────┤
│ [Input: Distribuidora Marco  ]  │
│ [Salvar Nome da Distribuidora]  │
├─────────────────────────────────┤
│ Config. Telegram                 │
│ Exportar Dados (Backup)          │
│ Importar Dados (Restaurar)       │
│ ...                              │
└─────────────────────────────────┘
```

## 🐛 Troubleshooting

### Nome não está sendo salvo
- Verifique se localStorage está ativado
- Tente limpar cache do navegador
- Recarregue a página

### Arquivo não contém distribuidora
- Verifique se nome foi salvo em Configurações
- Feche o dia novamente
- Verifique localStorage

### Slug não está correto
- Slugify remove acentos e caracteres especiais
- Exemplo: "Argo Lívios" → "argo_livios"
- Comportamento é determinístico

## 📚 Documentação Adicional

- **CHANGELOG_V7.0.md**: Detalhes técnicos das alterações
- **CHECKLIST_V7.0.md**: Checklist completo de implementação
- **README_V6.0.md**: Documentação da versão anterior
- **README_V5.5.md**: Documentação de versões anteriores

## 🔄 Migração de V6.0 para V7.0

A migração é **100% automática**:
- Todos os dados existentes são preservados
- Campo de distribuidora é opcional
- Valor padrão é usado se não informado
- Nenhuma ação necessária do usuário

## 📞 Suporte

Para problemas ou dúvidas:
1. Verifique console (F12 → Console)
2. Consulte documentação
3. Verifique localStorage (F12 → Application → localStorage)

## 📄 Licença

Este projeto é propriedade de DistAgua Lívios.

## 🎉 Conclusão

O **DistAgua Lívios V7.0** oferece uma solução elegante e não invasiva para identificação de distribuidora, preparando o sistema para múltiplas distribuidoras no futuro Painel do Dono.

---

**Versão:** 7.0  
**Data:** 28 de Abril de 2026  
**Status:** ✅ Pronto para Produção  
**Compatibilidade:** V6.0 ✓ | V5.5 ✓ | V5.4 ✓
