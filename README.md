# TaxReform | Calculadora IBS/CBS — Simples Nacional Pro

Simulador técnico e estratégico para tomada de decisão no Simples Nacional frente à Reforma Tributária sobre o Consumo (**Emenda Constitucional nº 132/2023**, **Lei Complementar nº 123/2006**, **LC 214/2025**, **Resoluções CGSN nº 186/2026 e nº 200/2026** e **Resolução do Senado nº 61/2026**).

> Visual padrão Hub Fiscal (navy, azul e esmeralda), fonte Plus Jakarta Sans, com logotipo e favicon próprios.

---

## 🎯 Principais Funcionalidades

1. **Alíquota da CBS (Federal) Totalmente Editável**:
   - Padrão de 2027: **CBS de 10,4% e IBS de 0,1%** (Resolução do Senado nº 61/2026), com cobrança de CBS/IBS só a partir de **01/03/2027**; tributos atuais até 28/02/2027 e Simples puro sem destaque obrigatório até essa data.
   - Os campos seguem editáveis (digitar ou slider) para cenários, com presets de CBS `10,40% (2027)`, `11,00% (cenário)` e `12,00% (cenário alto)`.
   - Alíquota do IBS (Subnacional) também ajustável, com exibição instantânea do **IVA Total (CBS + IBS)**.

2. **Cálculo Oficial da LC 123/2006 por RBT12**:
   - Eliminação de alíquotas estáticas fixas.
   - Tabelas completas dos **Anexos I, II, III, IV e V** com alíquotas nominais e parcelas a deduzir oficiais.
   - Aplicação da fórmula legal da alíquota efetiva:  
     $$\text{Alíquota Efetiva} = \frac{(\text{RBT12} \times \text{Alíquota Nominal}) - \text{Parcela a Deduzir}}{\text{RBT12}}$$
   - Partição exata dos tributos substituídos (PIS, COFINS, ICMS ou ISS) conforme cada faixa e anexo.

3. **Cronograma Escalonado da Transição (2026 a 2033)**:
   - **2026 (Ano Teste)**: CBS 0,9% e IBS 0,1% compensáveis com PIS/Cofins.
   - **2027 (CBS Plena)**: CBS de 10,4% e IBS de 0,1% (Resolução do Senado nº 61/2026), cobrança a partir de 01/03/2027; ICMS e ISS continuam no DAS.
   - **2029 a 2032 (Transição do IBS)**: Redução gradual do ICMS/ISS à proporção de 1/10 ao ano.
   - **2033 (Regime Pleno Definitivo)**: Vigência integral do IVA Dual (~26,5%).

4. **Métrica de Ponto de Equilíbrio (Break-Even de Vendas B2B)**:
   - Apuração do percentual exato de faturamento com clientes PJ necessário para cobrir o sobrecusto fiscal e operacional do modelo híbrido.
   - Barra visual de status em relação à meta de break-even.

5. **Custo Oculto de Conformidade**:
   - Campo para estimar honorários contábeis e sistemas de TI para entrega de obrigações acessórias (SPED, auditoria de XMLs, conciliação de débito/crédito).

6. **Compartilhamento de Simulações (URL State)**:
   - Todos os dados inseridos (ano, CBS, IBS, anexo, receita, RBT12, B2B, compras, folha e custos) são sincronizados em tempo real nos parâmetros da URL.
   - Botão **"Compartilhar"** copia o link direto para a área de transferência.

7. **Impressão e Emissão de Parecer Técnico (PDF)**:
   - Estilos `@media print` otimizados para gerar um relatório executivo formal, pronto para anexar a propostas de consultoria tributária.

8. **Proteção de Código com Texto Copiável**:
   - Bloqueio de atalhos comuns de inspeção (`F12`, `Ctrl+Shift+I`, `Ctrl+Shift+J`, `Ctrl+Shift+C`, `Ctrl+U`, `Ctrl+S`).
   - Botão direito inteligente: bloqueia a inspeção se não houver seleção, mas **permite a cópia de qualquer texto ou valor selecionado**.
   - Atalho `Ctrl + C` totalmente mantido e operacional.

---

## 🚀 Como Publicar no GitHub Pages

Para atualizar o seu site no GitHub Pages (`silvioalbqrq/TaxReform`):

1. Clone o repositório existente ou abra a pasta local:
   ```bash
   git clone https://github.com/silvioalbqrq/TaxReform.git
   cd TaxReform
   ```
2. Substitua o `index.html` e envie os arquivos de identidade visual: `favicon.svg`, `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `favicon-48x48.png`, `apple-touch-icon.png`, `android-chrome-192x192.png`, `android-chrome-512x512.png`, `logo.svg`, `logo-text.svg`, `logo-white.svg` e `site.webmanifest`.
3. Faça o commit e o push para o GitHub:
   ```bash
   git add index.html README.md
   git commit -m "feat: Aliquota da CBS customizavel, calculo RBT12 e protecao"
   git push origin main
   ```
4. O GitHub Pages atualizará o site automaticamente em:  
   `https://silvioalbqrq.github.io/TaxReform/`

---

## 🗓️ Histórico de atualizações

- **30/12/2026** — Resolução CGSN nº 200/2026 incorporada à página principal e à aba IBS/CBS Dentro ou Fora do DAS: opção pelo regime regular já exercida válida, com eficácia suspensa de 01/01 a 28/02/2027; DAS de jan./fev. de 2027 pela tributação em vigor em 31/12/2026 (Anexos I a V da Resolução CGSN nº 140/2018), sem apuração nem parcela de IBS/CBS no Simples nesse bimestre; janelas de setembro/2026 e de cancelamento até 30/11/2026 marcadas como encerradas; cobrança de IBS/CBS a partir de 01/03/2027. Fórmulas e cenários inalterados.

- **29/12/2026** — Página principal atualizada: padrão de 2027 com CBS de 10,4% e IBS de 0,1% (Resolução do Senado nº 61/2026), marco de cobrança em 01/03/2027 (tributos atuais até 28/02/2027; Simples puro sem destaque obrigatório até essa data), remoção dos textos de calibragem/estimativa da CBS e dos defaults de 8,8%; cenários de 2029/2033 rotulados como cenário aritmético do teto legal, sem alíquota futura fixada.

- **26/12/2026** — Nova aba **IBS/CBS Dentro ou Fora do DAS** (`ibs-cbs-dentro-ou-fora-do-das.html`): simulador mensal calculável no navegador comparando o Simples puro (IBS/CBS dentro do DAS) com o regime regular de IBS/CBS (fora do DAS) em 2027, com CBS 10,4% e IBS 0,1% editáveis (Resolução do Senado nº 61/2026), cinco cenários 100% hipotéticos carregáveis e ressalvas (classificação, crédito do cliente, fluxo de caixa, DAS de jan./fev. de 2027, janela de março/2027). Link no cabeçalho da calculadora principal.
- **26/12/2026** — Aba **IBS/CBS Dentro ou Fora do DAS** mais compacta: espaçamentos, fontes e campos menores, entradas e parâmetros 2027 no mesmo cartão em grade densa, cenários em faixa compacta, resultado enxuto com destaque para a diferença (B − A) e o equilíbrio, e ressalvas em bloco recolhível, sem perder nenhuma. Fórmulas, cenários hipotéticos e valores inalterados.
- **26/12/2026** — Aba **IBS/CBS Dentro ou Fora do DAS** com o mesmo ícone e favicon da Calculadora IBS/CBS: conjunto `favicon.ico`/`favicon.svg`/PNG 16×16 e 32×32, `apple-touch-icon.png`, `site.webmanifest`, `theme-color` `#0b1f3a` e `logo.svg` no cabeçalho, reaproveitando os arquivos já existentes no repositório.
