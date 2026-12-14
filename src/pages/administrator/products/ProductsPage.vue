
<template>
  <q-page class="elegant-container" flat>
    <!-- ================================================== -->
    <!-- HEADER & TABS                                       -->
    <!-- ================================================== -->
    <q-card-section class="row justify-between items-center q-pb-none">
      <div class="row items-center q-gutter-sm">
        <q-tabs
          v-model="activeTab"
          dense
          class="text-grey-7 bg-white shadow-1 rounded-borders"
          active-color="primary"
          indicator-color="primary"
          align="left"
          narrow-indicator
        >
          <q-tab
            name="catalog"
            icon="inventory_2"
            label="Master Products Catalog"
          />

          <q-tab
            name="resale"
            icon="point_of_sale"
            label="Resale Pricing & Margins"
          />
        </q-tabs>
      </div>

      <!-- CREATE PRODUCT BUTTON -->
      <div v-if="activeTab === 'catalog'">
        <ProductCreate />
      </div>
    </q-card-section>

    <!-- ================================================== -->
    <!-- TAB PANELS                                          -->
    <!-- ================================================== -->
    <q-tab-panels
      v-model="activeTab"
      animated
      class="bg-transparent q-mt-md"
    >
      <!-- ================================================== -->
      <!-- MASTER PRODUCTS CATALOG                            -->
      <!-- ================================================== -->
      <q-tab-panel name="catalog" class="q-pa-none">
        <q-card flat class="q-pa-md bg-white shadow-1 rounded-borders">

          <!-- CATALOG HEADER -->
          <div class="row justify-between items-center q-mb-md">
            <div class="text-subtitle1 text-weight-bold text-grey-9">
              Global Products Master List
            </div>

            <div class="q-gutter-x-xs">
              <q-badge label="Bread" color="brown-13" text-color="white" />
              <q-badge label="Selecta" color="red-6" text-color="white" />
              <q-badge label="Softdrinks" color="accent" text-color="white" />
              <q-badge label="Nestle" color="brown-7" text-color="white" />
              <q-badge label="Other" color="blue-grey-7" text-color="white" />
            </div>
          </div>

          <!-- PRODUCT TABLE -->
          <ProductTable />

          <!-- ================================================== -->
          <!-- SUPER ADMIN ONLY VALUATION CARDS                  -->
          <!-- ================================================== -->
          <div
            v-if="isSuperAdmin"
            class="row q-col-gutter-md q-mt-md"
          >
            <div class="col-12 col-sm-6 col-md-4">
              <valuation-card
                title="Total Cost Valuation"
                :value="totalCost"
              />
            </div>

            <div class="col-12 col-sm-6 col-md-4">
              <valuation-card
                title="Total Retail Valuation"
                :value="totalRetail"
              />
            </div>

            <div class="col-12 col-sm-6 col-md-4">
              <valuation-card
                title="Potential Gross Profit"
                :value="potentialProfit"
              />
            </div>
          </div>

        </q-card>
      </q-tab-panel>

      <!-- ================================================== -->
      <!-- RESALE PRICING & MARGINS                            -->
      <!-- ================================================== -->
      <q-tab-panel name="resale" class="q-pa-none">
        <ResalePricingPanel
          :is-super-admin="isSuperAdmin"
          @open-ledger="handleOpenLedger"
        />
      </q-tab-panel>
    </q-tab-panels>

    <!-- ================================================== -->
    <!-- PRODUCT MOVEMENT & AUDIT LEDGER                     -->
    <!-- ================================================== -->
    <ProductMovementLedger
      v-if="selectedProductForLedger"
      v-model="ledgerDialogVisible"
      :branch-id="selectedProductForLedger.branch_id"
      :product-id="selectedProductForLedger.product_id"
      :product-name="selectedProductForLedger.product_name"
      :category="selectedProductForLedger.category"
    />

  </q-page>
</template>

<script setup>
import { ref, computed, watchEffect } from "vue";
import { useUsersStore } from "src/stores/user";

import ProductCreate from "./components/ProductCreate.vue";
import ProductTable from "./components/ProductTable.vue";
import ResalePricingPanel from "./components/ResalePricingPanel.vue";
import ProductMovementLedger from "./components/ProductMovementLedger.vue";

const usersStore = useUsersStore();

// ======================================================
// USER ROLE
// ======================================================

const currentRole = computed(() => {
  const userData = usersStore.userData;

  return (
    userData?.role ??
    userData?.dat?.role ??
    userData?.value?.role ??
    userData?.data?.role ??
    ""
  );
});

// Normalize role:
// "Super Admin"  -> "superadmin"
// "super_admin"  -> "superadmin"
// "SUPER-ADMIN"  -> "superadmin"
const normalizedRole = computed(() => {
  return String(currentRole.value)
    .trim()
    .toLowerCase()
    .replace(/[^a-z]/g, "");
});

// SUPER ADMIN ACCESS
const isSuperAdmin = computed(() => {
  return normalizedRole.value === "superadmin";
});

// ======================================================
// TEMPORARY ROLE DEBUGGING
// Remove this after confirming the role detection.
// ======================================================

watchEffect(() => {
  console.log("========== PRODUCT PAGE ROLE CHECK ==========");
  console.log("User Data:", usersStore.userData);
  console.log("Detected Role:", currentRole.value);
  console.log("Normalized Role:", normalizedRole.value);
  console.log("Is Super Admin:", isSuperAdmin.value);
  console.log("=============================================");
});

// ======================================================
// PRODUCT VALUATION
// ======================================================

const totalCost = computed(() => {
  return Number(usersStore.totalCost ?? 0);
});

const totalRetail = computed(() => {
  return Number(usersStore.totalRetail ?? 0);
});

const potentialProfit = computed(() => {
  return totalRetail.value - totalCost.value;
});

// ======================================================
// TAB MANAGEMENT
// ======================================================

const activeTab = ref("catalog");

// ======================================================
// PRODUCT MOVEMENT LEDGER
// ======================================================

const ledgerDialogVisible = ref(false);
const selectedProductForLedger = ref(null);

const handleOpenLedger = (productRow) => {
  if (!productRow) return;

  selectedProductForLedger.value = productRow;
  ledgerDialogVisible.value = true;
};
</script>

<style lang="scss" scoped>
.elegant-container {
  background: #f7f8fc;
  padding: 1.5rem;
  border-radius: 8px;
}

.rounded-borders {
  border-radius: 12px;
}
</style>
