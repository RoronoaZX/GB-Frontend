
<template>
  <div class="non-vat-report">

    <!-- DATE RANGE -->
    <div class="report-date-row">
      <div class="date-information">
        <q-icon name="calendar_month" />
        <span class="date-label">From:</span>
        <strong>{{ formatDateToCustomString(startDate) }}</strong>
      </div>

      <div class="date-information">
        <q-icon name="event" />
        <span class="date-label">To:</span>
        <strong>{{ formatDateToCustomString(endDate) }}</strong>
      </div>
    </div>

    <!-- TOOLBAR -->
    <div class="report-toolbar">

      <!-- DATE NAVIGATION -->
      <div class="date-navigation">
        <q-btn
          flat
          no-caps
          dense
          class="navigation-btn"
          icon="chevron_left"
          label="PREV"
          @click="onPrev"
        />

        <q-separator vertical class="toolbar-divider" />

        <q-btn
          flat
          no-caps
          dense
          class="navigation-btn current-btn"
          icon="today"
          label="CURRENT"
          @click="onCurrent"
        />

        <q-separator vertical class="toolbar-divider" />

        <q-btn
          flat
          no-caps
          dense
          class="navigation-btn"
          icon-right="chevron_right"
          label="NEXT"
          @click="onNext"
        />
      </div>

      <!-- ACTION BUTTONS -->
      <div class="report-actions">
        <AddNonVATReport />

        <q-btn
          no-caps
          unelevated
          icon="download"
          label="EXCEL"
          class="excel-btn"
          @click="downloadExcel"
        />
      </div>

    </div>

    <!-- LOADING STATE -->
    <div v-if="loading" class="table-loading">
      <q-markup-table flat class="modern-table">
        <thead>
          <tr>
            <th
              v-for="col in tableColumns"
              :key="col.name"
              class="text-center"
            >
              <q-skeleton
                type="text"
                width="60%"
                class="q-mx-auto"
              />
            </th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="n in 5" :key="n">
            <td
              v-for="col in tableColumns"
              :key="col.name"
              class="text-center"
            >
              <q-skeleton
                type="text"
                width="50%"
                class="q-mx-auto"
              />
            </td>
          </tr>
        </tbody>
      </q-markup-table>
    </div>

    <!-- REPORT DATA -->
    <div v-else>

      <!-- EMPTY STATE -->
      <div
        v-if="birReports.length === 0"
        class="empty-state"
      >
        <div class="empty-icon">
          <q-icon name="receipt_long" size="42px" />
          <q-icon
            name="search"
            size="19px"
            class="empty-search-icon"
          />
        </div>

        <div class="empty-title">
          No records found
        </div>

        <div class="empty-description">
          There are no Non-VAT reports for the selected date range.
        </div>

        <div class="empty-hint">
          <q-icon name="info_outline" size="15px" />
          Try selecting another month or add a new report.
        </div>
      </div>

      <!-- DATA TABLE -->
      <q-table
        v-else
        flat
        class="modern-table"
        :columns="tableColumns"
        :rows="birReports"
        row-key="name"
        v-model:pagination="tablePagination"
        :rows-per-page-options="[0]"
        separator="horizontal"
        hide-bottom
      >

        <!-- DATE -->
        <template v-slot:body-cell-created_at="props">
          <q-td :props="props" align="center">
            <div class="editable-cell">
              <span>
                {{ formatDate(props.row.created_at) }}
              </span>

              <q-tooltip>Edit Date</q-tooltip>
            </div>

            <q-popup-edit
              @update:model-value="(val) => {
                props.row.created_at = val;
                updateDate(props.row, val);
              }"
              :model-value="formatDateInput(props.row.created_at)"
              buttons
              title="Edit Date"
              v-slot="scope"
            >
              <q-input
                v-model="scope.value"
                dense
                autofocus
                type="date"
                @keyup.enter="scope.set"
              />
            </q-popup-edit>
          </q-td>
        </template>

        <!-- RECEIPT NUMBER -->
        <template v-slot:body-cell-receipt_no="props">
          <q-td :props="props" align="center">
            <div class="editable-cell">
              <span>{{ props.row.receipt_no }}</span>
              <q-tooltip>Edit Receipt No.</q-tooltip>
            </div>

            <q-popup-edit
              v-model="props.row.receipt_no"
              @update:model-value="(val) =>
                updateReceiptNo(props.row, val)"
              buttons
              title="Edit Receipt No."
              v-slot="scope"
            >
              <q-input
                v-model="scope.value"
                dense
                autofocus
                counter
                @keyup.enter="scope.set"
              />
            </q-popup-edit>
          </q-td>
        </template>

        <!-- DESCRIPTION -->
        <template v-slot:body-cell-description="props">
          <q-td :props="props" align="center">
            <div class="editable-cell">
              <span>
                {{ (props.row.description || '').toUpperCase() }}
              </span>
              <q-tooltip>Edit Description</q-tooltip>
            </div>

            <q-popup-edit
              v-model="props.row.description"
              @update:model-value="(val) =>
                updateDescription(props.row, val)"
              buttons
              title="Edit Description"
              v-slot="scope"
            >
              <q-input
                v-model="scope.value"
                dense
                autofocus
                counter
                @keyup.enter="scope.set"
              />
            </q-popup-edit>
          </q-td>
        </template>

        <!-- ADDRESS -->
        <template v-slot:body-cell-address="props">
          <q-td :props="props" align="center">
            <div class="editable-cell">
              <span>
                {{ (props.row.address || '').toUpperCase() }}
              </span>
              <q-tooltip>Edit Address</q-tooltip>
            </div>

            <q-popup-edit
              v-model="props.row.address"
              @update:model-value="(val) =>
                updateAddress(props.row, val)"
              buttons
              title="Edit Address"
              v-slot="scope"
            >
              <q-input
                v-model="scope.value"
                dense
                autofocus
                counter
                @keyup.enter="scope.set"
              />
            </q-popup-edit>
          </q-td>
        </template>

        <!-- TIN NUMBER -->
        <template v-slot:body-cell-tin_no="props">
          <q-td :props="props" align="center">
            <div class="editable-cell">
              <span>{{ props.row.tin_no || '—' }}</span>
              <q-tooltip>Edit TIN No.</q-tooltip>
            </div>

            <q-popup-edit
              v-model="props.row.tin_no"
              @update:model-value="(val) =>
                updateTinNo(props.row, val)"
              buttons
              title="Edit TIN No."
              v-slot="scope"
            >
              <q-input
                v-model="scope.value"
                dense
                autofocus
                counter
                @keyup.enter="scope.set"
              />
            </q-popup-edit>
          </q-td>
        </template>

        <!-- AMOUNT -->
        <template v-slot:body-cell-amount="props">
          <q-td :props="props" align="center">
            <span class="amount-cell">
              {{ formatPrice(props.row.amount) }}
            </span>

            <q-popup-edit
              v-model="props.row.amount"
              @update:model-value="(val) =>
                updateAmount(props.row, val)"
              auto-save
              v-slot="scope"
            >
              <q-input
                v-model="scope.value"
                dense
                autofocus
                type="number"
                @keyup.enter="scope.set"
              />
            </q-popup-edit>
          </q-td>
        </template>

      </q-table>
    </div>

  </div>
</template>


<script setup>
import { computed, onMounted, ref } from "vue";
import { useBirReportsStore } from "src/stores/bir-reports";
import { useRoute } from "vue-router";
import { date as quasarDate } from "quasar";
import { date } from "quasar";
import * as XLSX from "xlsx";
import AddNonVATReport from "./AddNonVATReport.vue";
import {
  updateReceiptNo,
  updateDescription,
  updateAddress,
  updateTinNo,
  updateAmount,
  updateDate,
} from "src/composables/non-vat/nonVatTableAPiRequest";
import { useBirReportTableColumns } from "src/composables/non-vat/nonVatTableColumns";

const birReportsStore = useBirReportsStore();
const birReports = computed(() => birReportsStore.NonVatReports);
const route = useRoute();
const branchId = route.params.branch_id;
/* console.log("branchId", branchId); */
const branchData = ref([]);
/* console.log("branchData", branchData.value); */
const startDate = ref("");
const endDate = ref("");
const pagination = ref({
  rowsPerPage: 0,
});
const loading = ref(true);
const showNoDataMessage = ref(false);

const fetchBranchData = async (branchId) => {
  try {
    const response = await birReportsStore.fetchBranchData(branchId);
    branchData.value = response;
    // showNoDataMessage.value = branchData.value.length === 0;
    /* console.log("branchData", branchData.value); */
  } catch (error) {
    console.error("Error fetching branch data:", error);
    // showNoDataMessage.value = true;
  }
};

onMounted(() => {
  if (branchId) {
    fetchBranchData(branchId);
  }
});

// Function to initialize the current 15-day range
const initializeDateRange = () => {
  const formattedDate = date.formatDate(new Date(), "YYYY-MM-DD");
  const { startDate: newStartDate, endDate: newEndDate } =
    getBirReportMonthly(formattedDate);
  startDate.value = newStartDate;
  endDate.value = newEndDate;

  // Get the current month text for the report
  // const monthText = getMonthText(formattedDate);
  // console.log(monthText);
};
// Import column definitions and default pagination from the composable
const { columns: tableColumns, pagination: tablePagination } =
  useBirReportTableColumns();

const formatDateInput = (val) => {
  return date.formatDate(val, "YYYY-MM-DD"); // for <input type="date">
};

const getBirReportMonthly = (formattedDate) => {
  if (!formattedDate) {
    console.error("Invalid formatted date:", formattedDate);
    return { startDate: null, endDate: null };
  }

  const year = formattedDate.slice(0, 4);
  const month = formattedDate.slice(5, 7);

  const startDate = `${year}-${month}-01`;

  // Get last day of the month
  const lastDay = new Date(year, parseInt(month), 0).getDate(); // `0` gets the last day of the previous month
  const endDate = `${year}-${month}-${lastDay.toString().padStart(2, "0")}`;

  /* console.log("Start of Month:", startDate); */
  /* console.log("End of Month:", endDate); */

  return { startDate, endDate };
};

const formatDateToCustomString = (dateString) => {
  const date = new Date(dateString); // Convert the date string to a Date object
  if (isNaN(date.getTime())) return " - - - "; // Check if the date is valid

  // Get the month as a short name
  const options = { month: "short", day: "2-digit", year: "numeric" };
  const formattedDate = date
    .toLocaleDateString("en-US", options)
    .replace(",", "");

  // Replace the month with the desired format
  const [month, day, year] = formattedDate.split(" ");
  return `${month}. ${day}, ${year}`; // Reformat to the desired output
};

const formattedStart = formatDateToCustomString(startDate.value);
/* console.log("formattedStart", formattedStart); */

const fetchNonVatBirReports = async (branchId) => {
  /* console.log("branchId", branchId); */
  /* console.log("startDate", startDate.value); */
  /* console.log("endDate", endDate.value); */

  try {
    // if (branchId)
    await birReportsStore.fetchNonVatBirReports(
      branchId,
      startDate.value,
      endDate.value
    );
    showNoDataMessage.value = birReports.value.length === 0;
  } catch (error) {
    console.error("Error fetching BIR reports:", error);
    showNoDataMessage.value = true;
  } finally {
    loading.value = false;
  }
};

const formatDate = (dateString) => {
  return quasarDate.formatDate(dateString, "MMMM D, YYYY");
};

const formatPrice = (price) => {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "PHP",
  }).format(price);
};

// "Prev" Button Action: Move to the previous 15-day range
const onPrev = () => {
  loading.value = true;
  showNoDataMessage.value = false;
  const prevDate = new Date(startDate.value);
  prevDate.setDate(prevDate.getDate() - 15); // Shift by 15 days back
  const { startDate: newStartDate, endDate: newEndDate } = getBirReportMonthly(
    date.formatDate(prevDate, "YYYY-MM-DD")
  );
  startDate.value = newStartDate;
  endDate.value = newEndDate;

  if (branchId) {
    fetchNonVatBirReports(branchId);
  }
};

// "Current" Button Action: Reset to the current 15-day period
const onCurrent = () => {
  loading.value = true;
  showNoDataMessage.value = false;
  initializeDateRange();
  if (branchId) {
    fetchNonVatBirReports(branchId);
  }
};

// "Next" Button Action: Move to the next 15-day range
const onNext = () => {
  loading.value = true;
  showNoDataMessage.value = false;
  const nextDate = new Date(endDate.value);
  nextDate.setDate(nextDate.getDate() + 1); // Shift to the start of the next period
  const { startDate: newStartDate, endDate: newEndDate } = getBirReportMonthly(
    date.formatDate(nextDate, "YYYY-MM-DD")
  );
  startDate.value = newStartDate;
  endDate.value = newEndDate;
  if (branchId) {
    fetchNonVatBirReports(branchId);
  }
};

// Initialize the date range when the component loads
initializeDateRange();

onMounted(() => {
  initializeDateRange(); // ensure date is always the current month
  if (branchId) {
    fetchNonVatBirReports(branchId); // fetch the current month data
  }
});

// const branchBirReports = [
//   {
//     name: "date",
//     label: "Date",
//     align: "center",
//     field: (row) => row.created_at,
//     format: formatDate,
//   },
//   {
//     name: "receipt_no",
//     label: "Receipt No.",
//     align: "center",
//     field: (row) => row.receipt_no,
//   },
//   {
//     name: "description",
//     label: "Description",
//     align: "center",
//     field: (row) => row.description,
//     format: (val) => val.toUpperCase(),
//   },
//   {
//     name: "address",
//     label: "Address",
//     align: "center",
//     field: (row) => row.address,
//     format: (val) => val.toUpperCase(),
//   },
//   {
//     name: "tin_no",
//     label: "TIN No.",
//     align: "center",
//     field: (row) => row.tin_no,
//   },
//   {
//     name: "amount",
//     label: "Gross",
//     align: "center",
//     field: (row) => formatPrice(row.amount),
//   },
//   {
//     name: "purchase",
//     label: "Purchase",
//     align: "center",
//     field: (row) => formatPrice((row.amount / 1.12).toFixed(2)),
//   },
//   {
//     name: "input_tax",
//     label: "Input Tax",
//     align: "center",
//     field: (row) => formatPrice(((row.amount / 1.12) * 0.12).toFixed(2)),
//   },
//   // format: (val) => `$${val.toFixed(2)}`,
// ];

// Function to extract month and year from startDate
const getMonthAndYear = (dateString) => {
  const date = new Date(dateString);
  if (isNaN(date.getTime())) return "Invalid Date"; // Check if the date is valid

  // Get the month and year in the format 'Month Year'
  const options = { month: "long", year: "numeric" };
  return date.toLocaleDateString("en-US", options); // e.g., "April 2025"
};

// Usage
const monthAndYear = computed(() => getMonthAndYear(startDate.value));

const downloadExcel = () => {
  const workbook = XLSX.utils.book_new();

  // Define styles
  const boldCenterStyle = {
    font: { bold: true },
    alignment: { horizontal: "center" },
  };
  const centerAlignStyle = { alignment: { horizontal: "center" } };

  // Sheet data
  const sheetData = [
    [{ v: branchData.value[0].name, s: boldCenterStyle }], // Bold Center
    [{ v: branchData.value[0].location, s: centerAlignStyle }],
    [""], // Empty row
    [{ v: branchData.value.reportType, s: boldCenterStyle }],
    [
      {
        v: `AS FOR THE MONTH OF: ${monthAndYear.value}`,
        s: boldCenterStyle,
      },
    ],
    [""], // Empty row
    [
      { v: "DATE", s: boldCenterStyle },
      { v: "RECEIPT NO.", s: boldCenterStyle },
      { v: "DESCRIPTION", s: boldCenterStyle },
      { v: "ADDRESS", s: boldCenterStyle },
      { v: "TIN NUMBER", s: boldCenterStyle },
      { v: "GROSS", s: boldCenterStyle },
      { v: "PURCHASE", s: boldCenterStyle },
      { v: "INPUT TAX", s: boldCenterStyle },
    ],
  ];

  // Append data dynamically
  birReports.value.forEach((row) => {
    sheetData.push([
      { v: formatDate(row.created_at), s: centerAlignStyle },
      { v: row.receipt_no, s: centerAlignStyle },
      { v: row.description.toUpperCase() },
      { v: row.address.toUpperCase() },
      { v: row.tin_no, s: centerAlignStyle },
      { v: row.amount, s: centerAlignStyle },
      { v: (row.amount / 1.12).toFixed(2), s: centerAlignStyle },
      { v: ((row.amount / 1.12) * 0.12).toFixed(2), s: centerAlignStyle },
    ]);
  });

  // Create worksheet with styles
  const worksheet = XLSX.utils.aoa_to_sheet(sheetData);

  // Set column widths
  worksheet["!cols"] = [
    { wch: 12 }, // DATE
    { wch: 12 }, // RECEIPT NO.
    { wch: 30 }, // DESCRIPTION
    { wch: 35 }, // ADDRESS
    { wch: 18 }, // TIN NUMBER
    { wch: 12 }, // GROSS
    { wch: 12 }, // PURCHASE
    { wch: 12 }, // INPUT TAX
  ];

  // Apply styles
  Object.keys(worksheet).forEach((cell) => {
    if (worksheet[cell].s) {
      worksheet[cell].s = worksheet[cell].s;
    }
  });

  // Append worksheet & export
  XLSX.utils.book_append_sheet(workbook, worksheet, "NON VAT BIR Report");
  XLSX.writeFile(workbook, `NON_VAT_BIR_Report_${monthAndYear.value}.xlsx`);
};
</script>


<style lang="scss" scoped>

.non-vat-report {
  width: 100%;
  background: #ffffff;
  color: #26364b;
}

/* =====================================
   DATE INFORMATION
===================================== */

.report-date-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 15px;
  padding: 12px 4px;
  margin-bottom: 12px;
}

.date-information {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #334155;
}

.date-information .q-icon {
  color: #7b8da6;
  font-size: 19px;
}

.date-label {
  color: #8793a3;
}

.date-information strong {
  font-weight: 650;
  color: #26364b;
}

/* =====================================
   TOOLBAR
===================================== */

.report-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 14px;
  padding: 5px 0 18px;
  margin-bottom: 12px;
}

.date-navigation,
.report-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.navigation-btn {
  min-height: 38px;
  padding: 0 12px;
  color: #53647a;
  border-radius: 7px;
  font-size: 12px;
  font-weight: 650;
  letter-spacing: 0.3px;
  transition: all 0.2s ease;
}

.navigation-btn:hover {
  color: #1769d2;
  background: #edf4ff;
}

.current-btn {
  color: #1769d2;
  font-weight: 750;
}

.toolbar-divider {
  height: 25px;
  background: #e4e9f0;
}

/* =====================================
   EXCEL BUTTON
===================================== */

.excel-btn {
  min-height: 39px;
  padding: 0 19px;
  border-radius: 7px;
  background: linear-gradient(135deg, #079d78, #087d61);
  color: #ffffff;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.4px;
  box-shadow: 0 3px 8px rgba(8, 125, 97, 0.16);
  transition: all 0.2s ease;
}

.excel-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 5px 12px rgba(8, 125, 97, 0.23);
}

/* =====================================
   TABLE
===================================== */

.modern-table {
  width: 100%;
  border-radius: 0;
  box-shadow: none;
  background: #ffffff;
}

.modern-table :deep(thead tr) {
  background: #f5f8fc;
}

.modern-table :deep(thead th) {
  height: 49px;
  padding: 12px 14px;
  color: #53647a;
  font-size: 11px;
  font-weight: 750;
  text-transform: uppercase;
  letter-spacing: 0.55px;
  border-bottom: 1px solid #e6ebf2;
  white-space: nowrap;
}

.modern-table :deep(tbody td) {
  height: 53px;
  padding: 10px 14px;
  color: #46566c;
  font-size: 12px;
  border-bottom: 1px solid #edf0f5;
}

.modern-table :deep(tbody tr) {
  transition: background 0.2s ease;
}

.modern-table :deep(tbody tr:hover) {
  background: #f7faff;
}

.modern-table :deep(.q-table__middle) {
  overflow-x: auto;
}

.editable-cell {
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 28px;
}

.editable-cell:hover {
  color: #1769d2;
}

.amount-cell {
  font-weight: 700;
  color: #1769d2;
  font-variant-numeric: tabular-nums;
}

/* =====================================
   EMPTY STATE
===================================== */

.empty-state {
  min-height: 390px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 30px 15px;
}

.empty-icon {
  width: 78px;
  height: 78px;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 17px;
  color: #7296c9;
  background: #f0f5fd;
  border-radius: 22px;
}

.empty-search-icon {
  position: absolute;
  right: -5px;
  bottom: -3px;
  padding: 5px;
  color: #ffffff;
  background: #4b8bdc;
  border: 3px solid #ffffff;
  border-radius: 50%;
  box-sizing: content-box;
}

.empty-title {
  font-size: 19px;
  font-weight: 750;
  color: #34445b;
  margin-bottom: 7px;
}

.empty-description {
  font-size: 13px;
  color: #8a96a7;
  line-height: 1.6;
}

.empty-hint {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-top: 17px;
  color: #8291a5;
  font-size: 11px;
}

/* =====================================
   LOADING
===================================== */

.table-loading {
  width: 100%;
  padding: 12px 0;
}

.table-loading :deep(.q-markup-table) {
  box-shadow: none;
  border-radius: 0;
}

/* =====================================
   RESPONSIVE
===================================== */

@media (max-width: 768px) {

  .report-date-row {
    flex-direction: column;
    align-items: flex-start;
  }

  .report-toolbar {
    align-items: flex-start;
    flex-direction: column;
  }

  .report-actions {
    width: 100%;
    justify-content: flex-end;
  }

  .date-navigation {
    width: 100%;
    justify-content: flex-start;
  }

  .navigation-btn {
    padding: 0 8px;
  }

  .modern-table :deep(thead th),
  .modern-table :deep(tbody td) {
    padding: 9px 10px;
    font-size: 11px;
  }

  .empty-state {
    min-height: 300px;
  }
}

</style>

