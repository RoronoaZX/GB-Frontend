
<template>
  <div class="expenses-report">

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

      <!-- EXPORT ACTION -->
      <div class="report-actions">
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
              v-for="col in branchBirReports"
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
              v-for="col in branchBirReports"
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

    <!-- REPORT CONTENT -->
    <div v-else>

      <!-- EMPTY STATE -->
      <div
        v-if="birReports.length === 0"
        class="empty-state"
      >

        <div class="empty-icon">
          <q-icon name="payments" size="42px" />
          <q-icon
            name="search"
            size="19px"
            class="empty-search-icon"
          />
        </div>

        <div class="empty-title">
          No expense records found
        </div>

        <div class="empty-description">
          There are no expense records for the selected date range.
        </div>

        <div class="empty-hint">
          <q-icon name="info_outline" size="15px" />
          Try selecting another month to view expense records.
        </div>

      </div>

      <!-- EXPENSES TABLE -->
      <q-table
        v-else
        flat
        class="modern-table"
        :columns="branchBirReports"
        :rows="birReports"
        v-model:pagination="pagination"
        :rows-per-page-options="[0]"
        separator="horizontal"
        hide-bottom
      >

        <!-- DATE -->
        <template v-slot:body-cell-date="props">
          <q-td :props="props" align="center">
            <div class="date-cell">
              <q-icon
                name="calendar_today"
                size="15px"
                color="grey-6"
              />
              <span>
                {{ formatDate(props.row.created_at) }}
              </span>
            </div>
          </q-td>
        </template>

        <!-- DESCRIPTION -->
        <template v-slot:body-cell-description="props">
          <q-td :props="props" align="left">
            <span class="description-cell">
              {{ (props.row.description || '—').toUpperCase() }}
            </span>
          </q-td>
        </template>

        <!-- GROSS -->
        <template v-slot:body-cell-amount="props">
          <q-td :props="props" align="right">
            <span class="amount-cell">
              {{ formatPrice(props.row.amount) }}
            </span>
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

const birReportsStore = useBirReportsStore();
const birReports = computed(() => birReportsStore.expensesReport);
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
    /* console.log("branchData", branchData.value); */
  } catch (error) {
    console.error("Error fetching branch data:", error);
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

const fetchExpensesReport = async (branchId) => {
  /* console.log("branchId", branchId); */
  /* console.log("startDate", startDate.value); */
  /* console.log("endDate", endDate.value); */

  try {
    // if (branchId)
    await birReportsStore.fetchExpensesReport(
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

// onMounted(() => {
//   if (branchId) {
//     fetchExpensesReport(branchId);
//   }
// });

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
    fetchExpensesReport(branchId);
  }
};

// "Current" Button Action: Reset to the current 15-day period
const onCurrent = () => {
  loading.value = true;
  showNoDataMessage.value = false;

  initializeDateRange();
  if (branchId) {
    fetchExpensesReport(branchId);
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
    fetchExpensesReport(branchId);
  }
};

// Initialize the date range when the component loads
initializeDateRange();

onMounted(() => {
  initializeDateRange(); // ensure date is always the current month
  if (branchId) {
    fetchExpensesReport(branchId); // fetch the current month data
  }
});

const branchBirReports = [
  {
    name: "date",
    label: "Date",
    align: "center",
    field: (row) => row.created_at,
    format: formatDate,
  },
  {
    name: "description",
    label: "Description",
    align: "center",
    field: (row) => row.description,
  },
  {
    name: "amount",
    label: "Gross",
    align: "center",
    field: (row) => formatPrice(row.amount),
  },
];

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
    alignment: { horizontal: "center", vertical: "center" },
  };
  const centerAlignStyle = {
    alignment: { horizontal: "center", vertical: "center" },
  };

  const headerStyle = {
    font: { bold: true },
    alignment: { horizontal: "center", vertical: "center" },
    border: {
      top: { style: "thin", color: { rgb: "000000" } },
      bottom: { style: "thin", color: { rgb: "000000" } },
      left: { style: "thin", color: { rgb: "000000" } },
      right: { style: "thin", color: { rgb: "000000" } },
    },
    fill: {
      fgColor: { rgb: "D9D9D9" }, // Light gray background
    },
  };

  // Sheet data
  const sheetData = [
    [{ v: branchData.value[0].name, s: boldCenterStyle }],
    [{ v: branchData.value[0].location, s: centerAlignStyle }],
    [""],
    [{ v: branchData.value.reportType, s: boldCenterStyle }],
    [{ v: `AS FOR THE MONTH OF: ${monthAndYear.value}`, s: boldCenterStyle }],
    [""],
    [
      { v: "DATE", s: headerStyle },
      { v: "DESCRIPTION", s: headerStyle },
      { v: "GROSS", s: headerStyle },
    ],
  ];

  // Append report data
  birReports.value.forEach((row) => {
    sheetData.push([
      { v: formatDate(row.created_at), s: centerAlignStyle },
      { v: row.description.toUpperCase(), s: centerAlignStyle },
      { v: row.amount, s: centerAlignStyle },
    ]);
  });

  // Create worksheet
  const worksheet = XLSX.utils.aoa_to_sheet(sheetData);

  // Column widths
  worksheet["!cols"] = [{ wch: 15 }, { wch: 40 }, { wch: 15 }];

  // Merge header cells (A1:C1, A2:C2, A4:C4, A5:C5)
  worksheet["!merges"] = [
    { s: { r: 0, c: 0 }, e: { r: 0, c: 2 } }, // Merge A1:C1
    { s: { r: 1, c: 0 }, e: { r: 1, c: 2 } }, // Merge A2:C2
    { s: { r: 3, c: 0 }, e: { r: 3, c: 2 } }, // Merge A4:C4
    { s: { r: 4, c: 0 }, e: { r: 4, c: 2 } }, // Merge A5:C5
  ];

  // Append and download
  XLSX.utils.book_append_sheet(workbook, worksheet, "EXPENSES BIR Report");
  XLSX.writeFile(workbook, `EXPENSES_BIR_Report_${monthAndYear.value}.xlsx`);
};
</script>



<style lang="scss" scoped>
.vat-report {
  width: 100%;
  background: #ffffff;
  color: #26364b;
}

/* DATE RANGE */

.report-date-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 15px;
  padding: 12px 4px;
  margin-bottom: 12px;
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

/* TOOLBAR */

.report-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  padding: 5px 0 18px;
  margin-bottom: 12px;
}

.date-navigation,
.report-action {
  display: flex;
  align-items: center;
  gap: 8px;
}

.navigation-btn {
  min-height: 3px;
  padding: 0 12px;
  color: #53647a;
  border-radius: 7px;
  font-size:12px;
  font-weight: 0.3px;
  letter-spacing: 0.3px;
  transition: all 0.2s ease;
}

.current-btn {
  color: #1769d2;
  font-weight: 750;
}

.toolbar-divider {
  height: 25px;
  background: #e4e9f0;
}

/* EXCEL */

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

/* TABLE */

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
  background: #f7afff;
}

.modern-table :deep(.q-table__middle) {
  overflow-x: auto
}

.editable-cell {
  cursor: pointer;
  display: inline-flex;
  align-items: center;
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

/* EMPTY STATE */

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
  background: #f0f5f9;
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

/* LOADING */

.table-loading {
  width: 100%;
  padding: 12px 0;
}

.table-loading :deep(.q-markup-table) {
  box-shadow: none;
  border-radius: 0;
}

/* RESPONSIVE */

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

  .date.navigation {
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


