---
layout: default
title: Simulador de crédito habitação
description: "Simulador gratuito de crédito habitação em Portugal. Calcule a prestação mensal, Euribor + spread, LTV, total de juros e taxa de esforço em segundos."
categories: [habitacao]
last_modified_at: 2026-12-21
---

# {{ page.title }}

Calcule abaixo a prestação mensal indicativa do seu [crédito habitação](/credito-habitacao/) em Portugal, o total de juros, o rácio de financiamento ([LTV](/siglas/#ltv)) e a [taxa de esforço (DSTI)](/siglas/#dsti). Os cálculos são feitos localmente no seu navegador, sem registo.

<div class="sim-box" id="sim-hab">
  <div class="sim-grid">
    <div class="sim-field">
      <label for="sh-property">Valor do imóvel (€)</label>
      <input id="sh-property" type="number" value="250000" min="30000" max="2000000" step="5000">
    </div>
    <div class="sim-field">
      <label for="sh-loan">Montante a financiar (€)</label>
      <input id="sh-loan" type="number" value="200000" min="10000" max="1500000" step="5000">
    </div>
    <div class="sim-field">
      <label for="sh-years">Prazo (anos, máx. 40)</label>
      <input id="sh-years" type="number" value="30" min="5" max="40" step="1">
    </div>
    <div class="sim-field">
      <label for="sh-income">Rendimento líquido mensal (€)</label>
      <input id="sh-income" type="number" value="2800" min="0" max="50000" step="100">
    </div>
    <div class="sim-field">
      <label for="sh-euribor">Euribor / Taxa Base (%)</label>
      <input id="sh-euribor" type="number" value="2.50" min="0" max="12" step="0.05">
    </div>
    <div class="sim-field">
      <label for="sh-spread">Spread (%)</label>
      <input id="sh-spread" type="number" value="0.75" min="0" max="6" step="0.05">
    </div>
  </div>

  <div class="sim-results" aria-live="polite">
    <div class="sim-main-label">Prestação mensal estimada</div>
    <div class="sim-main-value" id="sh-monthly">870,41 €</div>

    <div class="sim-stats">
      <div><span>TAN (Euribor + Spread)</span><strong id="sh-tan">3,25%</strong></div>
      <div><span>Financiamento (LTV)</span><strong id="sh-ltv">80,0%</strong></div>
      <div><span>Total de juros</span><strong id="sh-interest">113 349 €</strong></div>
      <div><span>Taxa de esforço</span><strong id="sh-dsti">31,1%</strong></div>
    </div>

    <p class="sim-note" id="sh-note">Perfil equilibrado dentro das referências do Banco de Portugal.</p>
  </div>

  <p class="sim-disclaimer">Simulação indicativa (amortização francesa, capital + juros). Não inclui seguros obrigatórios (vida e multirriscos), imposto do selo nem comissões bancárias. Consulte sempre a FINE de uma entidade autorizada.</p>
</div>

<script>
(function () {
  var eur = new Intl.NumberFormat('pt-PT', { style: 'currency', currency: 'EUR', minimumFractionDigits: 2, maximumFractionDigits: 2 });
  var eurInt = new Intl.NumberFormat('pt-PT', { style: 'currency', currency: 'EUR', minimumFractionDigits: 0, maximumFractionDigits: 0 });
  var pct = new Intl.NumberFormat('pt-PT', { minimumFractionDigits: 1, maximumFractionDigits: 2 });

  function get(id) { return document.getElementById(id); }
  function val(id, fb) {
    var n = parseFloat(String(get(id).value).replace(',', '.'));
    return isNaN(n) ? fb : n;
  }

  function update() {
    var property = Math.max(0, val('sh-property', 250000));
    var loan = Math.max(0, val('sh-loan', 200000));
    var years = Math.max(1, Math.min(40, val('sh-years', 30)));
    var income = Math.max(0, val('sh-income', 2800));
    var tan = Math.max(0, val('sh-euribor', 2.5)) + Math.max(0, val('sh-spread', 0.75));
    var months = Math.round(years * 12);

    var monthly = 0;
    if (loan > 0 && months > 0) {
      if (tan === 0) {
        monthly = loan / months;
      } else {
        var r = (tan / 100) / 12;
        var f = Math.pow(1 + r, months);
        monthly = loan * (r * f) / (f - 1);
      }
    }

    var totalInterest = Math.max(0, monthly * months - loan);
    var ltv = property > 0 ? (loan / property) * 100 : 0;
    var dsti = income > 0 ? (monthly / income) * 100 : 0;

    get('sh-monthly').textContent = eur.format(monthly);
    get('sh-tan').textContent = pct.format(tan) + '%';
    get('sh-ltv').textContent = pct.format(ltv) + '%';
    get('sh-interest').textContent = eurInt.format(totalInterest);
    get('sh-dsti').textContent = income > 0 ? pct.format(dsti) + '%' : '-';

    var note = get('sh-note');
    note.className = 'sim-note';
    if (ltv > 90) {
      note.className = 'sim-note is-warn';
      note.textContent = 'LTV de ' + pct.format(ltv) + '%: acima do limite geral de 90% do Banco de Portugal para HPP (salvo enquadramento na Garantia Pública Jovem até 35 anos).';
    } else if (income > 0 && dsti > 40) {
      note.className = 'sim-note is-danger';
      note.textContent = 'Taxa de esforço de ' + pct.format(dsti) + '%: acima dos 40% recomendados. Considere aumentar a entrada ou ajustar o prazo.';
    } else if (income > 0 && dsti > 35) {
      note.className = 'sim-note is-warn';
      note.textContent = 'Taxa de esforço de ' + pct.format(dsti) + '%: entre 35% e 40%. Simule também uma subida da Euribor (+1,5 p.p.).';
    } else {
      note.textContent = 'Perfil equilibrado: LTV de ' + pct.format(ltv) + '%' + (income > 0 ? ' e taxa de esforço de ' + pct.format(dsti) + '%.' : '.');
    }
  }

  ['sh-property', 'sh-loan', 'sh-years', 'sh-income', 'sh-euribor', 'sh-spread'].forEach(function (id) {
    get(id).addEventListener('input', update);
  });
  update();
})();
</script>

## Regras do Banco de Portugal a ter em conta na simulação

* **Limite de financiamento (LTV):** até **90%** do menor valor entre o preço de compra e a avaliação para habitação própria permanente (e até 80% para habitação secundária). Jovens até 35 anos elegíveis podem financiar até **100%** com [Garantia Pública no Crédito Habitação](/garantia-publica-credito-habitacao/).
* **Prazo máximo consoante a idade:** até **40 anos** para mutuários com 30 anos ou menos, **37 anos** entre 30 e 35 anos, e **35 anos** acima de 35 anos.
* **Taxa de esforço (DSTI):** os bancos testam a capacidade de pagamento com um acréscimo à taxa de juro (teste de stress), recomendando-se manter o total de prestações abaixo de 35% a 40% do rendimento líquido.
* **Taxa variável, fixa ou mista:** a taxa variável depende da [Euribor](/taxas-euribor/) (3, 6 ou 12 meses) + spread; a taxa mista fixa a prestação durante os primeiros 2 a 5 anos antes de passar a variável.

## O que preparar para pedir propostas oficiais (FINE)

Quando avançar da simulação indicativa para pedidos formais junto de vários bancos, compare sempre a [TAEG](/siglas/#taeg) e o [MTIC](/siglas/#mtic) na [FINE](/siglas/#fine), incluindo seguros de vida e multirriscos dentro e fora do banco.

Veja a lista completa de papéis pedidos na nossa [checklist de documentos para crédito habitação](/documentos-credito-habitacao/) e o guia [qual o melhor banco para pedir um crédito habitação](/qual-o-melhor-banco-para-pedir-um-credito-habitacao/).
