<template>
  <div>
    <!-- v-if="allRows.length > 3" -->
    <q-input
      v-model="filter"
      outlined
      dense
      debounce="300"
      placeholder="Search product, staff, destination..."
      class="q-mb-lg"
    >
      <template v-slot:prepend>
        <q-icon name="search" />
      </template>
    </q-input>
  </div>

  <!-- Skeletal Loading Table -->
  <div v-if="loading" class="q-pa-sm">
    <q-markup-table flat class="my-sticky-modern-table shadow-1 rounded-borders">
      <thead>
        <tr>
          <th v-for="col in productColumns" :key="col.name" class="text-center">
            <q-skeleton type="text" width="60%" class="q-mx-auto" />
          </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="n in 5" :key="n">
          <td v-for="col in productColumns" :key="col.name" class="text-center">
            <q-skeleton type="text" width="50%" class="q-mx-auto" />
          </td>
        </tr>
      </tbody>
    </q-markup-table>
  </div>

  <div v-else>
    <q-table
      :rows="rows"
      :columns="productColumns"
      row-key="id"
      flat
      square
      bordered
      v-model:pagination="pagination"
      :rows-per-page-options="[5, 10, 0]"
      :filter="filter"
      @request="handleRequest"
      class="my-sticky-modern-table shadow-1 rounded-borders"
      wrap-cells
      virtual-scroll
    >
      <template v-slot:body-cell-status="props">
        <q-td :props="props" class="text-center">
          <q-badge
            :color="getStatusColor(props.value)"
            text-color="white"
            class="q-pa-sm q-px-md text-weight-medium text-uppercase"
            rounded
            :label="props.value"
          />
        </q-td>
      </template>

      <template v-slot:body-cell-procedure="props">
        <q-td :props="props" class="text-center">
          <q-badge
            :color="getProcedureColor(props.value)"
            text-color="white"
            class="q-pa-sm q-px-md text-weight-medium text-uppercase"
            rounded
            :label="props.value"
          />
        </q-td>
      </template>

      <template v-slot:body-cell-product="props">
        <q-td :props="props">
          <div class="text-subtitle1 text-weight-medium text-primary">
            {{ props.value }}
          </div>
        </q-td>
      </template>

      <template v-slot:body-cell-action="props">
        <q-td :props="props" class="text-right">
          <q-btn
            flat
            round
            dense
            color="primary"
            icon="visibility"
            @click="viewDetails(props.row)"
          >
            <q-tooltip anchor="bottom middle"> View Details </q-tooltip>
          </q-btn>
        </q-td>
      </template>



      <template v-slot:no-data="{ icon, message }">
        <div class="full-width row flex-center text-accent q-gutter-sm q-py-xl">
          <q-icon :name="icon" size="2rem" />
          <span>
            {{ message || "No products found in this category" }}
          </span>
        </div>
      </template>
    </q-table>
  </div>
</template>

<script setup>
import { useDialogPluginComponent, useQuasar } from "quasar";
import { typographyFormat } from "src/composables/typography/typography-format";
import ViewDetails from "../components/ViewDetails.vue";
import { useBranchProductsStore } from "src/stores/branch-product";
import { useSalesReportsStore } from "src/stores/sales-report";
import { computed, onMounted, ref, watch } from "vue";
import { useRoute } from "vue-router";

const props = defineProps({
  category: {
    type: String,
    required: true,
  },
});

const filter = ref("");
const route = useRoute();

const { dialogRef, onDialogHide } = useDialogPluginComponent();

const maximizedToggle = ref(true);

const { formatDate, formatTime, formatFullname, capitalizeFirstLetter } =
  typographyFormat();

const salesReportsStore = useSalesReportsStore();
const userData = computed(() => salesReportsStore.user);

const branchId = computed(
  () =>
    route.params.branch_id ||
    route.params.id ||
    userData.value?.device?.reference_id ||
    userData.value?.device?.reference?.id ||
    ""
);

const $q = useQuasar();

const pagination = ref({
  page: 1,
  rowsPerPage: 10,
  rowsNumber: 0,
});

const closeDialog = () => {
  onDialogHide();
};

const branchProductsStore = useBranchProductsStore();
const branchProducts = computed(() => branchProductsStore.branchSendAddedProd);

const rows = ref([]);
const loading = ref(false);

const fetchASBranchProd = async (page = 1, rowsPerPage = 10, search = "") => {
  if (!branchId.value) return;
  loading.value = true;
  try {
    const p = Math.max(1, parseInt(page) || 1);
    const rpp = Math.max(1, parseInt(rowsPerPage) || 10);

    await branchProductsStore.fetchSendAddedBranchProducts(
      props.category,
      branchId.value,
      p,
      rpp,
      search
    );

    const { data, current_page, per_page, total } = branchProducts.value || {};

    rows.value = data || [];
    pagination.value = {
      page: current_page || 1,
      rowsPerPage: per_page || 10,
      rowsNumber: total || 0,
    };
  } catch (err) {
    console.error("Failed to load branch products:", err);
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchASBranchProd(1, 10, filter.value);
});

watch(
  () => [props.category, branchId.value],
  () => {
    pagination.value.page = 1;
    fetchASBranchProd(1, pagination.value.rowsPerPage || 10, filter.value);
  }
);

const handleRequest = (props) => {
  fetchASBranchProd(
    props.pagination.page,
    props.pagination.rowsPerPage,
    props.filter
  );
};

watch(filter, async (newVal) => {
  pagination.value.page = 1;
  await fetchASBranchProd(
    1,
    pagination.value.rowsPerPage || 10,
    newVal
  );
});

const getStatusColor = (status) => {
  const s = (status || "").toLowerCase();
  if (s.includes("pending")) return "orange";
  if (s.includes("confirmed") || s.includes("approved")) return "positive";
  if (s.includes("declined") || s.includes("reject")) return "negative";
  return "grey-7";
};

const getProcedureColor = (value) => {
  if (!value) return "grey";

  switch (value.toLowerCase()) {
    case "send":
      return "blue-6"; // Outgoing
    case "add":
      return "green-6"; // Incoming
    default:
      return "grey-6";
  }
};

const productColumns = [
  {
    name: "product",
    label: "Product",
    field: (row) => (row.product?.name ? capitalizeFirstLetter(row.product.name) : "N/A"),
    align: "left",
    sortable: true,
  },
  {
    name: "date",
    label: "Date / Time",
    field: (row) =>
      row.created_at
        ? `${formatDate(row.created_at)} ${formatTime(row.created_at)}`
        : "N/A",
    align: "left",
    sortable: true,
  },
  {
    name: "employee",
    label: "Staff",
    field: (row) => (row.employee ? formatFullname(row.employee) : "N/A"),
    align: "left",
    sortable: true,
  },
  {
    name: "procedure",
    label: "Procedure",
    field: (row) => (row.action ? capitalizeFirstLetter(row.action) : "N/A"),
    align: "left",
    sortable: true,
  },
  {
    name: "from_branch",
    label: "Source",
    field: (row) => (row.from_branch?.name ? capitalizeFirstLetter(row.from_branch.name) : "N/A"),
    align: "left",
    sortable: true,
  },
  {
    name: "to_branch",
    label: "Destination",
    field: (row) => (row.to_branch?.name ? capitalizeFirstLetter(row.to_branch.name) : "N/A"),
    align: "left",
    sortable: true,
  },
  {
    name: "status",
    label: "Status",
    field: (row) => (row.status ? capitalizeFirstLetter(row.status) : "N/A"),
    align: "center",
    sortable: true,
  },
  {
    name: "action",
    label: "Actions",
    align: "right",
  },
];

const viewDetails = (row) => {
  /* console.log("View:", row); */

  $q.dialog({
    component: ViewDetails,
    componentProps: {
      productDetails: row,
      category: props.category,
    },
  });
};
</script>

<style lang="scss" scoped>
.my-sticky-modern-table {
  max-height: 65vh;
  border-radius: 12px;
  overflow: hidden;
  background: white;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);

  thead th {
    background: #f8f9fa !important;
    color: #546e7a;
    font-weight: 600;
    text-transform: uppercase;
    font-size: 0.78rem;
    letter-spacing: 0.4px;
    position: sticky;
    top: 0;
    z-index: 1;
  }

  .q-td {
    padding: 14px 16px !important;
  }

  tr:hover {
    background: #f5faff !important;
    transition: background 0.18s ease;
  }
}

.opacity-85 {
  opacity: 0.85;
}
</style>
