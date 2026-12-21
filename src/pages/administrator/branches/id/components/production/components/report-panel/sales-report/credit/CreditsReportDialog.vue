
<template>
  <q-dialog
    ref="dialogRef"
    @hide="onDialogHide"
    transition-show="scale"
    transition-hide="scale"
  >
    <q-card class="credits-dialog">

      <!-- =============================================== -->
      <!-- HEADER                                          -->
      <!-- =============================================== -->

      <q-card-section class="credits-header">

        <div class="row items-center justify-between no-wrap">

          <div class="row items-center no-wrap">

            <div class="header-icon">
              <q-icon
                name="credit_card"
                size="32px"
              />
            </div>

            <div class="header-divider"></div>

            <div>
              <div class="text-h5 text-weight-bold">
                Credits Report
              </div>

              <div class="header-subtitle">
                Employee Credit Transactions
              </div>
            </div>

          </div>

          <q-btn
            icon="close"
            flat
            round
            dense
            color="white"
            class="close-btn"
            v-close-popup
          >
            <q-tooltip
              class="bg-blue-grey-9"
              :delay="200"
            >
              Close
            </q-tooltip>
          </q-btn>

        </div>

      </q-card-section>


      <!-- =============================================== -->
      <!-- SEARCH & ADD CREDITS                             -->
      <!-- =============================================== -->

      <q-card-section class="credits-toolbar">

        <div class="row items-center justify-between q-col-gutter-md">

          <!-- SEARCH -->
          <div class="col-12 col-sm-7 col-md-6">

            <q-input
              v-model="filter"
              outlined
              dense
              rounded
              clearable
              debounce="500"
              placeholder="Search employee or product..."
              class="credits-search"
            >

              <template v-slot:prepend>
                <q-icon
                  name="search"
                  color="primary"
                />
              </template>

            </q-input>

          </div>


          <!-- ADD CREDITS -->
          <div class="col-12 col-sm-auto">

            <div class="row justify-end">

              <AddingCredit
                :reports="creditReports"
                :user="props.user"
                :userId="props.userId"
                :saleReportId="props.salesReportId"
                :branchId="props.branchId"
              />

            </div>

          </div>

        </div>


        <!-- RECORD INFORMATION -->
        <div class="row items-center justify-between q-mt-md">

          <div class="row items-center q-gutter-sm">

            <q-icon
              name="receipt_long"
              color="grey-7"
              size="18px"
            />

            <span class="text-caption text-grey-7">
              Credit Records
            </span>

            <q-badge
              color="blue-1"
              text-color="blue-9"
              rounded
              class="q-px-sm q-py-xs"
            >
              {{ filteredRows.length }}
            </q-badge>

          </div>

          <div class="text-caption text-grey-6">
            Employee credit transaction summary
          </div>

        </div>

      </q-card-section>


      <!-- =============================================== -->
      <!-- CREDITS TABLE                                   -->
      <!-- =============================================== -->

      <q-card-section class="credits-table-section">

        <div class="credits-table-wrapper">

          <q-table
            :filter="filter"
            :virtual-scroll-sticky-size-start="48"
            flat
            :columns="creditProductsColumn"
            :rows="filteredRows"
            row-key="id"
            virtual-scroll
            v-model:pagination="pagination"
            :rows-per-page-options="[0]"
            hide-bottom
            class="credits-table sticky-header"
            style="height: 390px"
          >

            <!-- EMPLOYEE NAME -->
            <template v-slot:body-cell-name="slotProps">

              <q-td
                :props="slotProps"
                class="employee-cell"
              >

                <div class="row items-center justify-center no-wrap">

                  <div class="employee-avatar">
                    <q-icon
                      name="person"
                      size="17px"
                    />
                  </div>

                  <span class="employee-name">
                    {{
                      formatFullname(
                        slotProps.row.credit_user_id
                      ) || "N/A"
                    }}
                  </span>

                </div>

              </q-td>

            </template>


            <!-- PRODUCT NAME -->
            <template v-slot:body-cell-productName="slotProps">

              <q-td
                :props="slotProps"
                class="product-cell"
              >

                <div class="row items-center justify-center no-wrap">

                  <q-icon
                    name="inventory_2"
                    color="blue-grey-4"
                    size="17px"
                    class="q-mr-sm"
                  />

                  <span class="product-name">
                    {{
                      capitalizeFirstLetter(
                        slotProps.row.product?.name || "N/A"
                      )
                    }}
                  </span>

                </div>

              </q-td>

            </template>


            <!-- PIECES -->
            <template v-slot:body-cell-pieces="slotProps">

              <q-td
                :props="slotProps"
                class="pieces-cell"
              >

                <q-badge
                  color="blue-1"
                  text-color="blue-9"
                  class="pieces-badge"
                  rounded
                >
                  {{ Number(slotProps.row.pieces) || 0 }}
                  pcs
                </q-badge>

              </q-td>

            </template>


            <!-- PRICE -->
            <template v-slot:body-cell-price="slotProps">

              <q-td
                :props="slotProps"
                class="price-cell"
              >

                <span class="price-value">
                  {{ formatPrice(slotProps.row.price || 0) }}
                </span>

              </q-td>

            </template>


            <!-- TOTAL AMOUNT -->
            <template v-slot:body-cell-total_amount="slotProps">

              <q-td
                :props="slotProps"
                class="total-cell"
              >

                <span class="total-value">
                  {{
                    formatPrice(
                      slotProps.row.total_amount || 0
                    )
                  }}
                </span>

              </q-td>

            </template>


            <!-- EMPTY STATE -->
            <template v-slot:no-data>

              <div class="full-width column flex-center q-pa-xl">

                <q-icon
                  name="credit_card"
                  size="55px"
                  color="blue-grey-3"
                />

                <div class="text-subtitle1 text-weight-bold q-mt-md">
                  No Credit Records Found
                </div>

                <div class="text-caption text-grey-6 q-mt-xs">
                  No employee credit transactions match your search.
                </div>

              </div>

            </template>

          </q-table>

        </div>

      </q-card-section>


      <!-- =============================================== -->
      <!-- TOTAL CREDITS FOOTER                            -->
      <!-- =============================================== -->

      <q-card-section class="credits-footer">

        <div class="total-container">

          <div class="total-icon">

            <q-icon
              name="account_balance_wallet"
              size="27px"
            />

          </div>

          <div class="total-divider"></div>

          <div class="total-information">

            <div class="total-label">
              Overall Total Credits
            </div>

            <div class="total-caption">
              {{ filteredRows.length }} credit transaction(s)
            </div>

          </div>

          <q-space />

          <div class="total-amount">
            {{ formatPrice(overallTotal) }}
          </div>

        </div>

      </q-card-section>

    </q-card>
  </q-dialog>
</template>


<script setup>

// ================================================
// IMPORTS
// ================================================

import AddingCredit from "./AddingCredit.vue";

import {
  useDialogPluginComponent
} from "quasar";

import {
  ref,
  computed
} from "vue";

import {
  typographyFormat
} from "src/composables/typography/typography-format";


// ================================================
// TYPOGRAPHY
// ================================================

const {
  capitalizeFirstLetter,
  formatPrice,
  formatFullname
} = typographyFormat();


// ================================================
// DIALOG PLUGIN
// ================================================

const {
  dialogRef,
  onDialogHide
} = useDialogPluginComponent();

defineEmits([
  ...useDialogPluginComponent.emits
]);


// ================================================
// PROPS
// ================================================

const props = defineProps({

  reports: {
    type: Array,
    default: () => [],
  },

  user: {
    type: Object,
    default: () => ({}),
  },

  salesReportId: {
    type: Number,
    default: null,
  },

  userId: {
    type: Number,
    default: null,
  },

  branchId: {
    type: [String, Number],
    default: null,
  },

});


// ================================================
// SEARCH & PAGINATION
// ================================================

const filter = ref("");

const pagination = ref({
  rowsPerPage: 0,
});


// ================================================
// CREDIT REPORTS
// ================================================

const creditReports = computed(() => {

  return Array.isArray(props.reports)
    ? props.reports
    : [];

});


// ================================================
// FLATTEN CREDIT PRODUCTS
// ================================================

const filteredRows = computed(() => {

  return creditReports.value.flatMap((report) => {

    return (

      report.credit_products?.map((product) => {

        const pieces = Number(product.pieces) || 0;

        const price = Number(product.price) || 0;

        const totalAmount = pieces * price;

        return {

          ...product,

          total_amount: totalAmount,

        };

      }) || []

    );

  });

});


// ================================================
// TABLE COLUMNS
// ================================================

const creditProductsColumn = [

  {
    name: "name",
    label: "Employee Name",
    field: (row) => {
      return formatFullname(row.credit_user_id) || "N/A";
    },
    align: "center",
    sortable: true,
    headerStyle: "width: 25%",
  },

  {
    name: "productName",
    label: "Product Name",
    field: (row) => {
      return row.product?.name || "N/A";
    },
    align: "center",
    sortable: true,
    headerStyle: "width: 25%",
  },

  {
    name: "pieces",
    label: "Pieces",
    field: (row) => Number(row.pieces) || 0,
    align: "center",
    sortable: true,
    headerStyle: "width: 12%",
  },

  {
    name: "price",
    label: "Price",
    field: (row) => Number(row.price) || 0,
    align: "center",
    sortable: true,
    headerStyle: "width: 17%",
  },

  {
    name: "total_amount",
    label: "Total Amount",
    field: (row) => Number(row.total_amount) || 0,
    align: "center",
    sortable: true,
    headerStyle: "width: 21%",
  },

];


// ================================================
// OVERALL TOTAL CREDITS
// ================================================

const overallTotal = computed(() => {

  return filteredRows.value.reduce(
    (total, row) => {

      const amount = Number(row.total_amount) || 0;

      return total + (
        Number.isFinite(amount) ? amount : 0
      );

    },
    0
  );

});

</script>


<style lang="scss" scoped>

// ================================================
// MAIN DIALOG
// ================================================

.credits-dialog {

  width: 1100px;

  max-width: calc(100vw - 32px);

  max-height: 92vh;

  border-radius: 20px;

  overflow: hidden;

  display: flex;

  flex-direction: column;

  background: #f9fbff;

  box-shadow:
    0 18px 55px rgba(15, 42, 90, 0.20),
    0 4px 15px rgba(15, 42, 90, 0.08);

}


// ================================================
// HEADER
// ================================================

.credits-header {

  flex-shrink: 0;

  padding: 24px 30px;

  color: #ffffff;

  background:
    radial-gradient(
      circle at 85% 0%,
      rgba(45, 151, 255, 0.65),
      transparent 35%
    ),
    linear-gradient(
      120deg,
      #063b8f 0%,
      #0757bc 55%,
      #087be0 100%
    );

}


.header-icon {

  width: 58px;

  height: 58px;

  display: flex;

  align-items: center;

  justify-content: center;

  border-radius: 16px;

  color: #ffffff;

  background: rgba(255, 255, 255, 0.15);

  border: 1px solid rgba(255, 255, 255, 0.20);

}


.header-divider {

  width: 2px;

  height: 48px;

  margin: 0 22px;

  background: rgba(255, 255, 255, 0.45);

}


.header-subtitle {

  margin-top: 3px;

  font-size: 12px;

  letter-spacing: 1px;

  text-transform: uppercase;

  color: rgba(255, 255, 255, 0.75);

}


.close-btn {

  background: rgba(255, 255, 255, 0.13);

  transition: all 0.25s ease;

  &:hover {

    background: rgba(255, 255, 255, 0.25);

    transform: rotate(90deg);

  }

}


// ================================================
// TOOLBAR
// ================================================

.credits-toolbar {

  flex-shrink: 0;

  padding: 23px 30px 15px;

  background: #ffffff;

}


.credits-search {
  width: 100%;

  :deep(.q-field__control) {
    min-height: 46px;
    height: 46px;
    border-radius: 13px;
    background: #f9fbff;
  }

  // Default and active borders
  :deep(.q-field__control:before),
  :deep(.q-field__control:after) {
    border-radius: 13px;
  }

  // Default border
  :deep(.q-field__control:before) {
    border: 1px solid #dce5f1;
  }

  // Hover effect
  :deep(.q-field__control:hover:before) {
    border-color: #8cb5ed;
  }

  // Focused border
  :deep(.q-field--focused .q-field__control:after) {
    border: 2px solid #2583d8;
    border-radius: 13px;
  }

  // Input text
  :deep(.q-field__native) {
    font-size: 13px;
    color: #263b59;
  }

  // Search icon
  :deep(.q-field__prepend) {
    padding-right: 8px;
  }
}


// ================================================
// TABLE SECTION
// ================================================

.credits-table-section {

  flex: 1;

  min-height: 0;

  padding: 10px 30px 20px;

  background: #ffffff;

}


.credits-table-wrapper {

  overflow: hidden;

  border: 1px solid #e4eaf3;

  border-radius: 14px;

  background: #ffffff;

}


// ================================================
// QUASAR TABLE
// ================================================

.credits-table {

  background: #ffffff;

  color: #263b59;

  :deep(.q-table__middle) {

    max-height: 390px;

  }

  :deep(thead tr) {

    background: #edf4ff;

  }

  :deep(thead th) {

    position: sticky;

    top: 0;

    z-index: 2;

    height: 52px;

    padding: 12px 18px;

    background: #edf4ff;

    color: #17447f;

    font-size: 12px;

    font-weight: 800;

    letter-spacing: 0.5px;

    text-transform: uppercase;

    border-bottom: 1px solid #dce8f8;

  }

  :deep(tbody td) {

    height: 61px;

    padding: 12px 18px;

    font-size: 13px;

    color: #34445e;

    border-bottom: 1px solid #edf1f7;

  }

  :deep(tbody tr) {

    transition: background 0.2s ease;

  }

  :deep(tbody tr:hover) {

    background: #f5f9ff;

  }

  :deep(tbody tr:last-child td) {

    border-bottom: none;

  }

}


// ================================================
// EMPLOYEE
// ================================================

.employee-avatar {

  width: 29px;

  height: 29px;

  display: flex;

  align-items: center;

  justify-content: center;

  margin-right: 9px;

  border-radius: 50%;

  color: #1755a0;

  background: #e8f1ff;

}


.employee-name {

  color: #1e3a60;

  font-weight: 700;

  text-align: left;

}


// ================================================
// PRODUCT
// ================================================

.product-name {

  color: #465a75;

  font-weight: 600;

  text-align: left;

}


// ================================================
// PIECES
// ================================================

.pieces-badge {

  padding: 6px 12px;

  font-size: 11px;

  font-weight: 800;

}


// ================================================
// PRICE
// ================================================

.price-value {

  color: #64748b;

  font-weight: 600;

  font-variant-numeric: tabular-nums;

}


// ================================================
// TOTAL AMOUNT
// ================================================

.total-value {

  color: #1454a0;

  font-size: 14px;

  font-weight: 800;

  font-variant-numeric: tabular-nums;

}


// ================================================
// FOOTER
// ================================================

.credits-footer {

  flex-shrink: 0;

  padding: 0 30px 25px;

  background: #ffffff;

}


.total-container {

  display: flex;

  align-items: center;

  gap: 16px;

  padding: 19px 22px;

  border-radius: 17px;

  background:
    linear-gradient(
      110deg,
      #e9f2ff 0%,
      #dceaff 100%
    );

  border: 1px solid #d3e3fa;

}


.total-icon {

  width: 52px;

  height: 52px;

  display: flex;

  align-items: center;

  justify-content: center;

  flex-shrink: 0;

  border-radius: 15px;

  color: #ffffff;

  background: #1250a7;

}


.total-divider {

  width: 2px;

  height: 42px;

  background: #b3c9e9;

}


.total-information {

  display: flex;

  flex-direction: column;

  gap: 3px;

}


.total-label {

  color: #17447f;

  font-size: 15px;

  font-weight: 800;

}


.total-caption {

  color: #7890af;

  font-size: 11px;

}


.total-amount {

  padding: 12px 22px;

  border-radius: 12px;

  background:
    linear-gradient(
      120deg,
      #073b88,
      #1263c4
    );

  color: #ffffff;

  font-size: 21px;

  font-weight: 800;

  white-space: nowrap;

  font-variant-numeric: tabular-nums;

  box-shadow:
    0 5px 12px rgba(13, 72, 150, 0.18);

}


// ================================================
// RESPONSIVE
// ================================================

@media (max-width: 650px) {

  .credits-dialog {

    max-width: calc(100vw - 20px);

    max-height: 95vh;

    border-radius: 15px;

  }


  .credits-header {

    padding: 17px 18px;

  }


  .header-icon {

    width: 45px;

    height: 45px;

  }


  .header-divider {

    margin: 0 12px;

    height: 38px;

  }


  .credits-header .text-h5 {

    font-size: 18px;

  }


  .header-subtitle {

    font-size: 9px;

  }


  .credits-toolbar {

    padding: 18px 18px 12px;

  }


  .credits-table-section {

    padding: 8px 15px 15px;

  }


  .credits-table {

    :deep(thead th) {

      padding: 10px;

      font-size: 10px;

    }

    :deep(tbody td) {

      padding: 10px;

      font-size: 11px;

    }

  }


  .employee-avatar {

    display: none;

  }


  .employee-name,
  .product-name {

    font-size: 11px;

  }


  .total-value {

    font-size: 12px;

  }


  .credits-footer {

    padding: 0 15px 18px;

  }


  .total-container {

    flex-wrap: wrap;

    gap: 10px;

    padding: 15px;

  }


  .total-label {

    font-size: 13px;

  }


  .total-amount {

    width: 100%;

    text-align: center;

    font-size: 19px;

  }

}

</style>
