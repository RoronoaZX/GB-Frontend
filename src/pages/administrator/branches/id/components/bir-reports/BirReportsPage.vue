
<template>
  <div class="financial-reports-page">

    <!-- HEADER -->
    <div class="reports-header">
      <div class="reports-heading">
        <div class="heading-icon">
          <q-icon name="assessment" size="23px" />
        </div>

        <div>
          <div class="heading-title">Financial Reports</div>
          <div class="heading-subtitle">
            Manage and review your financial records
          </div>
        </div>
      </div>

      <!-- FLAT TABS -->
      <q-tabs
        v-model="tab"
        dense
        align="justify"
        indicator-color="transparent"
        class="report-tabs"
        no-caps
      >
        <q-tab name="non-VAT" class="report-tab non-vat-tab">
          <div class="tab-content">
            <q-icon name="receipt_long" />
            <span>NON-VAT</span>
          </div>
        </q-tab>

        <q-tab name="VAT" class="report-tab vat-tab">
          <div class="tab-content">
            <q-icon name="percent" />
            <span>VAT</span>
          </div>
        </q-tab>

        <q-tab name="expenses" class="report-tab expenses-tab">
          <div class="tab-content">
            <q-icon name="account_balance_wallet" />
            <span>EXPENSES</span>
          </div>
        </q-tab>
      </q-tabs>
    </div>

    <!-- CONTENT -->
    <q-tab-panels
      v-model="tab"
      animated
      transition-prev="slide-right"
      transition-next="slide-left"
      class="report-panels"
    >
      <q-tab-panel name="non-VAT" class="report-panel">
        <NonVAT />
      </q-tab-panel>

      <q-tab-panel name="VAT" class="report-panel">
        <VatReport />
      </q-tab-panel>

      <q-tab-panel name="expenses" class="report-panel">
        <ExpensesReport />
      </q-tab-panel>
    </q-tab-panels>

  </div>
</template>

<script setup>
import { ref } from "vue";

import NonVAT from "./components/NonVatReport.vue";
import VatReport from "./components/VatReport.vue";
import ExpensesReport from "./components/ExepensesReport.vue";

const tab = ref("non-VAT");
</script>

<style lang="scss" scoped>

/* =================================
   MAIN PAGE - NO CARD CONTAINERS
================================= */

.financial-reports-page {
  width: 100%;
  min-height: 100%;
  background: #ffffff;
}

/* =================================
   HEADER
================================= */

.reports-header {
  background: #ffffff;
  padding: 22px 24px 0;
}

.reports-heading {
  display: flex;
  align-items: center;
  gap: 13px;
  margin-bottom: 18px;
}

.heading-icon {
  width: 43px;
  height: 43px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  color: #1769d2;
  background: #eaf2ff;
}

.heading-title {
  font-size: 18px;
  font-weight: 750;
  color: #26364b;
}

.heading-subtitle {
  font-size: 12px;
  color: #8995a5;
  margin-top: 3px;
}

/* =================================
   TABS - CLEAN AND FLAT
================================= */

.report-tabs {
  min-height: 55px;
  border-bottom: 1px solid #e9edf3;
}

.report-tab {
  min-height: 55px;
  color: #8994a3;
  transition: color 0.2s ease;
}

.tab-content {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.5px;
}

.tab-content .q-icon {
  font-size: 20px;
}

/* Non-VAT */

.non-vat-tab {
  --tab-color: #d94b55;
}

.non-vat-tab.q-tab--active {
  color: #d94b55;
  border-bottom: 3px solid #d94b55;
}

/* VAT */

.vat-tab {
  --tab-color: #269c91;
}

.vat-tab.q-tab--active {
  color: #269c91;
  border-bottom: 3px solid #269c91;
}

/* Expenses */

.expenses-tab {
  --tab-color: #399b62;
}

.expenses-tab.q-tab--active {
  color: #399b62;
  border-bottom: 3px solid #399b62;
}

/* Hover */

.report-tab:not(.q-tab--active):hover {
  color: #1769d2;
  background: #f8faff;
}

/* =================================
   REPORT CONTENT
================================= */

.report-panels {
  background: #ffffff;
}

.report-panel {
  padding: 20px 24px;
  min-height: 580px;
  background: #ffffff;
}

/* =================================
   RESPONSIVE
================================= */

@media (max-width: 768px) {
  .reports-header {
    padding: 16px 12px 0;
  }

  .reports-heading {
    margin-bottom: 12px;
  }

  .heading-title {
    font-size: 16px;
  }

  .tab-content {
    flex-direction: column;
    gap: 4px;
    font-size: 10px;
  }

  .tab-content .q-icon {
    font-size: 18px;
  }

  .report-panel {
    padding: 12px 8px;
  }
}

</style>
