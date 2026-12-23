
<template>
  <q-dialog
    ref="dialogRef"
    @hide="onDialogHide"
    transition-show="scale"
    transition-hide="scale"
  >
    <q-card class="expenses-dialog">

      <!-- ================================================= -->
      <!-- HEADER                                            -->
      <!-- ================================================= -->

      <q-card-section class="expenses-header">
        <div class="row items-center justify-between no-wrap">

          <div class="row items-center no-wrap">
            <div class="header-icon">
              <q-icon
                name="receipt_long"
                size="32px"
              />
            </div>

            <div class="header-divider"></div>

            <div>
              <div class="text-h5 text-weight-bold">
                Expenses Report
              </div>

              <div class="header-subtitle">
                Expense Records & Summary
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


      <!-- ================================================= -->
      <!-- SEARCH & ACTION TOOLBAR                            -->
      <!-- ================================================= -->

      <q-card-section class="expenses-toolbar">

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
              placeholder="Search expense name or description..."
              class="expenses-search"
            >
              <template v-slot:prepend>
                <q-icon
                  name="search"
                  color="primary"
                />
              </template>

            </q-input>

          </div>

          <!-- ADD EXPENSE -->
          <div class="col-12 col-sm-auto">
            <div class="row justify-end">

              <AddingExpenses
                :reports="expensesReports"
                :user="props.user"
                :sales_report_id="props.sales_report_id"
                :user_id="props.user_id"
                :created_at="props.created_at"
              />

            </div>
          </div>

        </div>

        <!-- RECORD INFORMATION -->
        <div class="row items-center justify-between q-mt-md">

          <div class="row items-center q-gutter-sm">

            <q-icon
              name="list_alt"
              color="grey-7"
              size="18px"
            />

            <span class="text-caption text-grey-7">
              Expense Records
            </span>

            <q-badge
              color="blue-1"
              text-color="blue-9"
              rounded
              class="q-px-sm q-py-xs"
            >
              {{ expensesReports.length }}
            </q-badge>

          </div>

          <div class="text-caption text-grey-6">
            Click a record to edit its information
          </div>

        </div>

      </q-card-section>


      <!-- ================================================= -->
      <!-- EXPENSES TABLE                                    -->
      <!-- ================================================= -->

      <q-card-section class="expenses-table-section">

        <div class="expenses-table-wrapper">

          <q-table
            :filter="filter"
            :virtual-scroll-sticky-size-start="48"
            flat
            :columns="expensesReportColumn"
            :rows="filteredRows"
            row-key="id"
            virtual-scroll
            v-model:pagination="pagination"
            :rows-per-page-options="[0]"
            hide-bottom
            class="expenses-table sticky-header"
            style="height: 390px"
          >

            <!-- EXPENSE NAME -->
            <template v-slot:body-cell-name="slotProps">

              <q-td
                :props="slotProps"
                class="expense-name-cell"
              >

                <div class="row items-center justify-center no-wrap">

                  <span class="expense-name">
                    {{ capitalizeFirstLetter(slotProps.row.name || "N/A") }}
                  </span>

                  <q-icon
                    name="edit"
                    size="14px"
                    color="grey-5"
                    class="edit-indicator q-ml-sm"
                  />

                </div>

                <q-popup-edit
                  v-model="slotProps.row.name"
                  auto-save
                  v-slot="scope"
                  buttons
                  label-set="Save"
                  label-cancel="Cancel"
                  @update:model-value="
                    (val) => updateName(slotProps.row, val)
                  "
                >

                  <q-input
                    v-model="scope.value"
                    dense
                    outlined
                    autofocus
                    counter
                    maxlength="150"
                    class="text-capitalize"
                    @keyup.enter="scope.set"
                  />

                </q-popup-edit>

              </q-td>

            </template>


            <!-- DESCRIPTION -->
            <template v-slot:body-cell-description="slotProps">

              <q-td
                :props="slotProps"
                class="expense-description-cell"
              >

                <div class="row items-center justify-center no-wrap">

                  <span class="expense-description">
                    {{
                      capitalizeFirstLetter(
                        slotProps.row.description || "N/A"
                      )
                    }}
                  </span>

                  <q-icon
                    name="edit"
                    size="14px"
                    color="grey-5"
                    class="edit-indicator q-ml-sm"
                  />

                </div>

                <q-popup-edit
                  v-model="slotProps.row.description"
                  auto-save
                  v-slot="scope"
                  buttons
                  label-set="Save"
                  label-cancel="Cancel"
                  @update:model-value="
                    (val) => updateDescription(slotProps.row, val)
                  "
                >

                  <q-input
                    v-model="scope.value"
                    dense
                    outlined
                    autofocus
                    counter
                    maxlength="255"
                    class="text-capitalize"
                    @keyup.enter="scope.set"
                  />

                </q-popup-edit>

              </q-td>

            </template>


            <!-- AMOUNT -->
            <template v-slot:body-cell-amount="slotProps">

              <q-td
                :props="slotProps"
                class="expense-amount-cell"
              >

                <div class="row items-center justify-center no-wrap">

                  <span class="expense-amount">
                    {{ formatPrice(slotProps.row.amount || 0) }}
                  </span>

                  <q-icon
                    name="edit"
                    size="14px"
                    color="grey-5"
                    class="edit-indicator q-ml-sm"
                  />

                </div>

                <q-popup-edit
                  v-model="slotProps.row.amount"
                  auto-save
                  v-slot="scope"
                  buttons
                  label-set="Save"
                  label-cancel="Cancel"
                  @update:model-value="
                    (val) => updateAmount(slotProps.row, val)
                  "
                >

                  <q-input
                    v-model.number="scope.value"
                    dense
                    outlined
                    autofocus
                    type="number"
                    min="0"
                    step="0.01"
                    prefix="₱"
                    @keyup.enter="scope.set"
                  />

                </q-popup-edit>

              </q-td>

            </template>


            <!-- EMPTY STATE -->
            <template v-slot:no-data>

              <div class="full-width column flex-center q-pa-xl">

                <q-icon
                  name="receipt_long"
                  size="55px"
                  color="blue-grey-3"
                />

                <div class="text-subtitle1 text-weight-bold q-mt-md">
                  No Expenses Found
                </div>

                <div class="text-caption text-grey-6 q-mt-xs">
                  There are no expense records matching your search.
                </div>

              </div>

            </template>

          </q-table>

        </div>

      </q-card-section>


      <!-- ================================================= -->
      <!-- TOTAL EXPENSES FOOTER                              -->
      <!-- ================================================= -->

      <q-card-section class="expenses-footer">

        <div class="total-container">

          <div class="total-icon">
            <q-icon
              name="receipt_long"
              size="27px"
            />
          </div>

          <div class="total-divider"></div>

          <div class="total-information">

            <div class="total-label">
              Overall Total Expenses
            </div>

            <div class="total-caption">
              {{ expensesReports.length }} expense record(s)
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
import AddingExpenses from "./AddingExpenses.vue";

import { useDialogPluginComponent } from "quasar";

import { api } from "src/boot/axios";

import { ref, computed } from "vue";

import {
  typographyFormat
} from "src/composables/typography/typography-format";


// =====================================================
// TYPOGRAPHY
// =====================================================

const {
  capitalizeFirstLetter,
  formatPrice
} = typographyFormat();


// =====================================================
// DIALOG PLUGIN
// =====================================================

const {
  dialogRef,
  onDialogHide
} = useDialogPluginComponent();

defineEmits([
  ...useDialogPluginComponent.emits
]);


// =====================================================
// PROPS
// =====================================================

const props = defineProps({
  reports: {
    type: Array,
    default: () => [],
  },

  user: {
    type: Object,
    default: () => ({}),
  },

  sales_report_id: {
    type: Number,
    default: null,
  },

  user_id: {
    type: Number,
    default: null,
  },

  created_at: {
    type: String,
    default: "",
  },
});


// =====================================================
// SEARCH & PAGINATION
// =====================================================

const filter = ref("");

const pagination = ref({
  rowsPerPage: 0,
});


// =====================================================
// EXPENSE RECORDS
// =====================================================

const expensesReports = computed(() => {
  return Array.isArray(props.reports)
    ? props.reports
    : [];
});

const filteredRows = computed(() => {
  return expensesReports.value;
});


// =====================================================
// UPDATE EXPENSE NAME
// =====================================================

const updateName = async (data, val) => {

  try {

    await api.put(
      "/api/update-expenses-sales-name-report/" + data.id,
      {
        name: val,
      }
    );

  } catch (error) {

    console.error(
      "Failed to update expense name:",
      error
    );

  }

};


// =====================================================
// UPDATE EXPENSE DESCRIPTION
// =====================================================

const updateDescription = async (data, val) => {

  try {

    await api.put(
      "/api/update-expenses-sales-description-report/" + data.id,
      {
        description: val,
      }
    );

  } catch (error) {

    console.error(
      "Failed to update expense description:",
      error
    );

  }

};


// =====================================================
// UPDATE EXPENSE AMOUNT
// =====================================================

const updateAmount = async (data, val) => {

  const amount = Number(val);

  if (!Number.isFinite(amount) || amount < 0) {
    console.error("Invalid expense amount:", val);
    return;
  }

  try {

    await api.put(
      "/api/update-expenses-sales-amount-report/" + data.id,
      {
        amount,
      }
    );

  } catch (error) {

    console.error(
      "Failed to update expense amount:",
      error
    );

  }

};


// =====================================================
// TABLE COLUMNS
// =====================================================

const expensesReportColumn = [

  {
    name: "name",
    label: "Expenses Name",
    field: (row) => row.name || "N/A",
    align: "left",
    sortable: true,
    headerStyle: "width: 32%",
  },

  {
    name: "description",
    label: "Description",
    field: (row) => row.description || "N/A",
    align: "left",
    sortable: true,
    headerStyle: "width: 43%",
  },

  {
    name: "amount",
    label: "Amount",
    field: (row) => Number(row.amount) || 0,
    align: "right",
    sortable: true,
    headerStyle: "width: 25%",
  },

];


// =====================================================
// OVERALL TOTAL EXPENSES
// =====================================================

const overallTotal = computed(() => {

  return expensesReports.value.reduce(
    (total, row) => {

      const amount = Number(row.amount) || 0;

      return total + (
        Number.isFinite(amount) ? amount : 0
      );

    },
    0
  );

});

</script>


<style lang="scss" scoped>

// =====================================================
// MAIN DIALOG
// =====================================================

.expenses-dialog {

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


// =====================================================
// HEADER
// =====================================================

.expenses-header {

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


// =====================================================
// TOOLBAR
// =====================================================

.expenses-toolbar {

  flex-shrink: 0;

  padding: 23px 30px 15px;

  background: #ffffff;

}


.expenses-search {
  width: 100%;

  :deep(.q-field__control) {
    min-height: 46px;
    height: 46px;
    border-radius: 13px;
    background: #f9fbff;
  }

  // DEFAULT BORDER - GREY

  :deep(.q-field__control::before) {
    border: 1.5px solid #dce5f1 !important;
    border-radius: 13px;
    opacity: 1;
    transition: border-color 0.25s ease;
  }

  // HOVER - LIGHT GREY
  :deep(.q-field__control:hover::before) {
    border-color: #b8c6d9 !important;
  }

  // FOCUS BORDER - HIDDEN BY DEFAULT
  :deep(.q-field__control::after) {
    border: 2px solid #287acb !important;
    border-radius: 13px;
    opacity: 0;
    transform: scale3d(0, 1, 1);
    transition: 
      transform 0.25s ease,
      opacity 0.25s ease;
  }

  // SHOW BLUE BORDER ONLY WHEN FOCUSED
  :deep(.q-field--focused .q-field__control::after) {
    opacity: 1;
    transform: scale3d(1,1,1);
  }

  // INPUT TEXT
  :deep(.q-field__native) {
    font-size: 13px;
    color: #263b59;
    padding-left: 4px;
  }

  // SEARCH ICON
  :deep(.q-field__prepend) {
    color: #287acb;
  }


}

// =====================================================
// TABLE SECTION
// =====================================================

.expenses-table-section {

  flex: 1;

  min-height: 0;

  padding: 10px 30px 20px;

  background: #ffffff;

}


.expenses-table-wrapper {

  overflow: hidden;

  border: 1px solid #e4eaf3;

  border-radius: 14px;

  background: #ffffff;

}


// =====================================================
// QUASAR TABLE
// =====================================================

.expenses-table {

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


// =====================================================
// TABLE CELL STYLES
// =====================================================

.expense-name {

  color: #1e3a60;

  font-weight: 700;

  text-align: left;

}


.expense-description {

  color: #68788f;

  font-weight: 500;

  text-align: left;

}


.expense-amount {

  color: #1454a0;

  font-size: 14px;

  font-weight: 800;

  font-variant-numeric: tabular-nums;

}


.edit-indicator {

  opacity: 0;

  transition: opacity 0.2s ease;

}


:deep(tbody tr:hover .edit-indicator) {

  opacity: 1;

}


// =====================================================
// TOTAL FOOTER
// =====================================================

.expenses-footer {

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


// =====================================================
// RESPONSIVE DESIGN
// =====================================================

@media (max-width: 650px) {

  .expenses-dialog {

    max-width: calc(100vw - 20px);

    max-height: 95vh;

    border-radius: 15px;

  }


  .expenses-header {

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


  .expenses-header .text-h5 {

    font-size: 18px;

  }


  .header-subtitle {

    font-size: 9px;

  }


  .expenses-toolbar {

    padding: 18px 18px 12px;

  }


  .expenses-table-section {

    padding: 8px 15px 15px;

  }


  .expenses-table {

    :deep(thead th) {

      padding: 10px;

      font-size: 10px;

    }

    :deep(tbody td) {

      padding: 10px;

      font-size: 11px;

    }

  }


  .expense-amount {

    font-size: 12px;

  }


  .expenses-footer {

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
