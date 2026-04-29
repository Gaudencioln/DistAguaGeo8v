# DistAgua Lívios - PWA de Vendas V6.0

## 🎯 Visão Geral

O **DistAgua Lívios V6.0** é uma Progressive Web App (PWA) completa para gerenciamento de vendas de água com suporte a **registro de visitas sem venda**, geolocalização inteligente e integração com Telegram.

A versão 6.0 adiciona um novo fluxo de "Registro de Visita" que permite aos vendedores registrar pontos visitados que não resultaram em compra, com motivo e observação, mantendo 100% de compatibilidade com versões anteriores.

## ✨ Principais Características

### Funcionalidades Existentes (V5.5)
- Registro rápido de vendas com baixa automática
- Controle de estoque (entrada, saída, inventário)
- Controle financeiro (custos e despesas)
- Gerenciamento de clientes com débito (vale)
- Fechamento de caixa automático
- Backup automático e envio via Telegram
- Mapa interativo com Leaflet
- Geolocalização na venda
- Funcionalidade 100% offline
- PWA instalável

### Novas Funcionalidades (V6.0)
- **Registro de Visita**: Novo fluxo para registrar visitas sem venda
- **Motivo de Não Compra**: Seleção entre 4 motivos predefinidos
- **Observação Opcional**: Campo livre para anotações
- **Lógica de 8 Metros**: Atualização inteligente de pontos próximos
- **Proteção de Pontos Positivos**: Vendas nunca são sobrescritas
- **Mapa Atualizado**: Exibe motivo e observação nos popups
- **Exportação Completa**: JSON inclui motivo e observação

## 🚀 Como Usar

### Para Vendedor

#### Registrar Venda (Existente)
1. Clique em "Registrar Venda"
2. Selecione cliente ou crie novo
3. Adicione itens e valores
4. Confirme para registrar

#### Registrar Visita (NOVO)
1. Clique em "Registro de Visita"
2. Selecione tipo: Comércio ou Residência
3. Selecione motivo:
   - Não quis comprar
   - Já tem estoque
   - Preço
   - Outro
4. Adicione observação (opcional)
5. Confirme para registrar

#### Visualizar Rota
1. Clique em "Mapa / Prospecção"
2. Selecione filtro: Hoje, Últimos 7 dias, Todos
3. Clique em um ponto para ver detalhes
4. Veja motivo e observação (se houver)

### Para Administrador

#### Fechar Dia
1. Clique em "Configurações"
2. Clique em "Fechar Caixa"
3. Sistema gera backup e arquivo de rota
4. Arquivo `geolocalizacao_rota.json` é enviado via Telegram

#### Analisar Rota
1. Receba arquivo JSON via Telegram
2. Abra em editor de texto ou Excel
3. Analise pontos visitados e motivos
4. Planeje estratégias de retorno

## 📊 Estrutura de Dados

### Ponto de Rota
```json
{
  "id": "1704067200000-abc123",
  "lat": -23.5505,
  "lng": -46.6333,
  "tipo": "comercio",
  "status": "visitado",
  "motivo": "Já tem estoque",
  "observacao": "Voltará em 3 dias",
  "vendaId": null,
  "ts": "2024-01-01T14:30:00.000Z"
}
```

### Arquivo de Exportação
```json
{
  "data": "2024-01-01",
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

## 🔐 Segurança e Privacidade

- Todos os dados armazenados localmente no IndexedDB
- Nenhum dado enviado para servidor (exceto backup via Telegram)
- Geolocalização solicitada apenas ao registrar visita
- Funciona 100% offline
- PWA com Service Worker para cache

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

## 🔧 Configuração

### Telegram
1. Clique em "Configurações"
2. Insira Token do Bot
3. Insira Chat ID
4. Salve configuração

### Backup
1. Clique em "Configurações"
2. Clique em "Fazer Backup" para exportar
3. Clique em "Restaurar Backup" para importar

## 📈 Lógica de 8 Metros

O sistema usa a fórmula de Haversine para calcular distância entre dois pontos GPS:

- Se houver ponto dentro de 8 metros:
  - Se status = "positivo": não altera (protege venda)
  - Se status = "visitado": atualiza motivo, observação e hora
- Se não houver: cria novo ponto com status "visitado"

Isso garante que:
1. Vendas nunca sejam perdidas
2. Múltiplas visitas ao mesmo local sejam consolidadas
3. Motivo mais recente seja registrado

## 🎨 Cores do Mapa

| Cor | Status | Significado |
|-----|--------|-------------|
| 🟢 Verde | positivo | Venda realizada |
| 🔴 Vermelho | visitado | Visita sem venda |
| 🟡 Amarelo | novo | Novo ponto |

## 📝 Notas Importantes

### Regra Crítica: Proteção de Pontos Positivos
Um ponto marcado como "positivo" (venda) **NUNCA** será alterado por um registro de visita. Isso garante que vendas não sejam perdidas.

### Motivo é Obrigatório
Ao registrar visita, o motivo deve ser selecionado. Observação é opcional.

### Geolocalização
- Solicitada apenas ao registrar visita
- Requer permissão do navegador
- Funciona com GPS, WiFi e rede móvel
- Precisão: ±10 metros

### Offline-First
O sistema funciona 100% offline:
- Dados armazenados localmente
- Sincronização quando online
- Telegram enviado quando conexão restaurada

## 🐛 Troubleshooting

### Geolocalização não funciona
- Verifique permissões do navegador
- Ative GPS no celular
- Tente novamente em local aberto

### Mapa não carrega
- Verifique conexão com internet
- Recarregue a página
- Limpe cache do navegador

### Backup não envia
- Verifique token do Telegram
- Verifique Chat ID
- Tente novamente quando online

## 📚 Documentação Adicional

- **CHANGELOG_V6.0.md**: Detalhes técnicos das alterações
- **CHECKLIST_V6.0.md**: Checklist de implementação
- **README_V5.5.md**: Documentação da versão anterior

## 🔄 Migração de V5.5 para V6.0

A migração é **100% automática**:
- Todos os dados existentes são preservados
- Nenhuma ação necessária do usuário
- Compatibilidade total com dados antigos
- IndexedDB atualizado automaticamente

## 📞 Suporte

Para problemas ou dúvidas:
1. Verifique console (F12 → Console)
2. Consulte documentação
3. Verifique logs do Telegram

## 📄 Licença

Este projeto é propriedade de DistAgua Lívios.

## 🎉 Conclusão

O **DistAgua Lívios V6.0** oferece uma solução completa e robusta para gerenciamento de vendas com suporte a prospecção inteligente. A nova funcionalidade de "Registro de Visita" permite análise detalhada de motivos de não compra, facilitando planejamento estratégico.

---

**Versão:** 6.0  
**Data:** 28 de Abril de 2026  
**Status:** ✅ Pronto para Produção  
**Compatibilidade:** V5.5 ✓ | V5.4 ✓ | V5.3 ✓
