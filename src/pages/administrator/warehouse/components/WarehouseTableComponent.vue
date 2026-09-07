<template>
  <div class="q-px-sm">
    <div class="row items-center q-mb-lg">
      <q-input
        v-model="filter"
        class="search-input"
        outlined
        dense
        placeholder="Search"
        rounded
        bg-color="white"
        debounce="100"
      >
        <template v-slot:append>
          <q-icon name="search" size="sm" color="grey-7" />
        </template>
      </q-input>
    </div>

    <!-- Skeletal Loading Table -->
    <div v-if="loading" class="q-pa-sm">
      <q-markup-table flat class="premium-table">
        <thead>
          <tr>
            <th class="text-left" style="width: 30%"><q-skeleton type="text" width="60%" /></th>
            <th class="text-left" style="width: 25%"><q-skeleton type="text" width="50%" /></th>
            <th class="text-left" style="width: 25%"><q-skeleton type="text" width="50%" /></th>
            <th class="text-center" style="width: 10%"><q-skeleton type="text" width="40%" class="q-mx-auto" /></th>
            <th class="text-left" style="width: 10%"><q-skeleton type="text" width="40%" /></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="n in 5" :key="n">
            <td>
              <div class="row items-center no-wrap">
                <q-skeleton type="circle" size="36px" class="q-mr-md" />
                <div style="flex: 1">
                  <q-skeleton type="text" width="80%" />
                </div>
              </div>
            </td>
            <td><q-skeleton type="text" width="70%" /></td>
            <td><q-skeleton type="text" width="60%" /></td>
            <td class="text-center"><q-skeleton type="text" width="40%" class="q-mx-auto" /></td>
            <td><q-skeleton type="rect" width="50px" height="20px" style="border-radius: 4px;" /></td>
          </tr>
        </tbody>
      </q-markup-table>
    </div>

    <div v-else>
      <div v-if="filteredRows.length === 0" class="data-error column items-center">
        <q-icon name="inventory" color="grey-4" size="6em" />
        <div class="text-h6 text-grey-6 q-mt-sm">No warehouses found</div>
      </div>

      <q-table
        v-else
        class="warehouse-table shadow-1"
        :filter="filter"
        flat
        bordered
        :columns="warehouseColumns"
        :rows="filteredRows"
        row-key="id"
        v-model:pagination="pagination"
        :rows-per-page-options="[10, 20, 50, 0]"
      >
        <!-- Header Customization -->
        <template v-slot:header="props">
          <q-tr :props="props" class="gradient-header text-white">
            <q-th
              v-for="col in props.cols"
              :key="col.name"
              :props="props"
              class="text-weight-bold"
            >
              {{ col.label }}
            </q-th>
          </q-tr>
        </template>

        <!-- Body Customization: Name Column -->
        <template v-slot:body-cell-name="props">
          <q-td :props="props" class="cursor-pointer editable-cell">
            <div class="row items-center no-wrap">
              <q-avatar
                size="sm"
                color="primary"
                text-color="white"
                class="q-mr-sm cursor-pointer shadow-1"
                @click.stop="goToWarehouse(props.row)"
              >
                {{ props.row.name ? props.row.name.charAt(0).toUpperCase() : 'W' }}
                <q-tooltip class="bg-primary">Open {{ props.row.name }}</q-tooltip>
              </q-avatar>
              <div class="column">
                <a @click.stop="goToWarehouse(props.row)" class="warehouse-link text-weight-bold">
                  {{ capitalizeFirstLetter(props.row.name) }}
                </a>
              </div>
              <q-icon name="edit" size="14px" color="grey-5" class="q-ml-xs edit-hint" />
            </div>

            <q-tooltip class="bg-blue-grey-8" :offset="[10, 10]">
              Click cell to edit Name (or click avatar/link to view details)
            </q-tooltip>

            <q-popup-edit
              v-model="props.row.name"
              @update:model-value="(val) => updateWarehouseField(props.row, 'name', val)"
              auto-save
              buttons
              label-set="Save"
              label-cancel="Cancel"
              title="Edit Warehouse Name"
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

        <!-- Body Customization: Location Column -->
        <template v-slot:body-cell-location="props">
          <q-td :props="props" class="cursor-pointer editable-cell">
            <div class="row items-center text-grey-8">
              <q-icon name="place" color="red-5" size="xs" class="q-mr-xs" />
              <span>{{ capitalizeFirstLetter(props.row.location) }}</span>
              <q-icon name="edit" size="14px" color="grey-5" class="q-ml-xs edit-hint" />
            </div>

            <q-tooltip class="bg-blue-grey-8" :offset="[10, 10]">
              Click to edit Location
            </q-tooltip>

            <q-popup-edit
              v-model="props.row.location"
              @update:model-value="(val) => updateWarehouseField(props.row, 'location', val)"
              auto-save
              buttons
              label-set="Save"
              label-cancel="Cancel"
              title="Edit Location"
              v-slot="scope"
            >
              <q-input
                v-model="scope.value"
                dense
                autofocus
                @keyup.enter="scope.set"
              />
            </q-popup-edit>
          </q-td>
        </template>

        <!-- Body Customization: Person In-Charge Column -->
        <template v-slot:body-cell-personIncharge="props">
          <q-td :props="props" class="cursor-pointer editable-cell">
            <div class="row items-center">
              <q-icon name="account_circle" color="blue-grey-4" size="xs" class="q-mr-xs" />
              <span>{{ getEmployeeDisplayName(props.row) }}</span>
              <q-icon name="edit" size="14px" color="grey-5" class="q-ml-xs edit-hint" />
            </div>

            <q-tooltip class="bg-blue-grey-8" :offset="[10, 10]">
              Click to edit Person In-charge
            </q-tooltip>

            <q-popup-edit
              v-model="props.row.employee_id"
              @update:model-value="(val) => updateWarehouseField(props.row, 'employee_id', val)"
              auto-save
              buttons
              label-set="Save"
              label-cancel="Cancel"
              title="Edit Person In-charge"
              v-slot="scope"
            >
              <q-select
                v-model="scope.value"
                :options="employeeOptions"
                option-label="label"
                option-value="value"
                emit-value
                map-options
                dense
                outlined
                use-input
                input-debounce="0"
                @filter="filterEmployees"
                behavior="menu"
                autofocus
                @keyup.enter="scope.set"
                style="min-width: 250px"
              />
            </q-popup-edit>
          </q-td>
        </template>

        <!-- Body Customization: Phone Column -->
        <template v-slot:body-cell-phone="props">
          <q-td :props="props" class="cursor-pointer editable-cell">
            <div class="row items-center justify-center text-grey-7">
              <q-icon name="phone" size="14px" class="q-mr-xs" />
              <span>{{ props.row.phone || 'N/A' }}</span>
              <q-icon name="edit" size="14px" color="grey-5" class="q-ml-xs edit-hint" />
            </div>

            <q-tooltip class="bg-blue-grey-8" :offset="[10, 10]">
              Click to edit Phone Number
            </q-tooltip>

            <q-popup-edit
              v-model="props.row.phone"
              @update:model-value="(val) => updateWarehouseField(props.row, 'phone', val)"
              auto-save
              buttons
              label-set="Save"
              label-cancel="Cancel"
              title="Edit Phone Number"
              v-slot="scope"
            >
              <q-input
                v-model="scope.value"
                dense
                autofocus
                mask="(+63) ### - ### - ####"
                placeholder="(+63) ### - ### - ####"
                @keyup.enter="scope.set"
              />
            </q-popup-edit>
          </q-td>
        </template>

        <!-- Body Customization: Status Column -->
        <template v-slot:body-cell-status="props">
          <q-td :props="props" class="cursor-pointer editable-cell">
            <div class="row items-center no-wrap">
              <q-badge
                rounded
                padding="xs md"
                class="text-weight-bold"
                :color="getWarehouseStatusBadgeColor(props.row.status)"
              >
                {{ (props.row.status || '').toUpperCase() }}
              </q-badge>
              <q-icon name="edit" size="14px" color="grey-5" class="q-ml-xs edit-hint" />
            </div>

            <q-tooltip class="bg-blue-grey-8" :offset="[10, 10]">
              Click to edit Status
            </q-tooltip>

            <q-popup-edit
              v-model="props.row.status"
              @update:model-value="(val) => updateWarehouseField(props.row, 'status', val)"
              auto-save
              buttons
              label-set="Save"
              label-cancel="Cancel"
              title="Edit Status"
              v-slot="scope"
            >
              <q-select
                v-model="scope.value"
                :options="['Open', 'Closed']"
                dense
                outlined
                behavior="menu"
                autofocus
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
import { ref, onMounted, computed, watch } from "vue";
import { useWarehousesStore } from "src/stores/warehouse";
import { useEmployeeStore } from "src/stores/employee";
import { useRouter } from "vue-router";
import { Loading } from "quasar";
import { typographyFormat } from "src/composables/typography/typography-format";
import { badgeColor } from "src/composables/badge-color/badge-color";

const { capitalizeFirstLetter, formatFullname } = typographyFormat();
const { getWarehouseStatusBadgeColor } = badgeColor();

const router = useRouter();
const warehouseStore = useWarehousesStore();
const employeeStore = useEmployeeStore();

const filter = ref("");
const loading = ref(true);
const warehouseRow = computed(() => warehouseStore.warehouses);
const showNoDataMessage = ref(false);
const pagination = ref({
  rowsPerPage: 10,
});

const employeeList = computed(() => {
  return (employeeStore.employees || []).map((emp) => ({
    label: `${emp.firstname || ""}${
      emp.middlename ? " " + emp.middlename.charAt(0) + "." : ""
    } ${emp.lastname || ""}`.trim(),
    value: emp.id,
  }));
});

const employeeOptions = ref([]);

const filterEmployees = (val, update) => {
  if (val === "") {
    update(() => {
      employeeOptions.value = employeeList.value;
    });
    return;
  }

  update(() => {
    const needle = val.toLowerCase();
    employeeOptions.value = employeeList.value.filter(
      (v) => v.label.toLowerCase().indexOf(needle) > -1
    );
  });
};

const getEmployeeDisplayName = (row) => {
  if (row.employees) {
    return formatFullname(row.employees);
  }
  if (row.employee_id) {
    const matched = employeeList.value.find((e) => e.value === row.employee_id);
    if (matched) return matched.label;
  }
  return "No Person in Charge";
};

const filteredRows = computed(() => {
  if (!filter.value) {
    return warehouseRow.value;
  }
  const needle = filter.value.toLowerCase();
  return warehouseRow.value.filter(
    (row) =>
      (row.name && row.name.toLowerCase().includes(needle)) ||
      (row.location && row.location.toLowerCase().includes(needle))
  );
});

onMounted(async () => {
  await Promise.all([reloadTableData(), loadEmployees()]);
});

const loadEmployees = async () => {
  try {
    await employeeStore.fetchAllEmployee();
    employeeOptions.value = employeeList.value;
  } catch (error) {
    console.error("Failed to load employees:", error);
  }
};

const reloadTableData = async () => {
  try {
    loading.value = true;
    await warehouseStore.fetchWarehouses();
    if (!warehouseRow.value.length) {
      showNoDataMessage.value = true;
    }
  } catch (error) {
    showNoDataMessage.value = true;
  } finally {
    loading.value = false;
  }
};

const updateWarehouseField = async (row, field, val) => {
  const payload = {
    name: row.name,
    location: row.location,
    employee_id: row.employee_id,
    phone: row.phone,
    status: row.status,
  };

  payload[field] = val;

  try {
    await warehouseStore.updateWarehouses(row.id, payload);
    await reloadTableData();
  } catch (error) {
    console.error(`Failed to update warehouse ${field}:`, error);
  }
};

const warehouseColumns = [
  {
    name: "name",
    label: "Name of Warehouse",
    align: "left",
    field: (row) => row.name,
    sortable: true,
  },
  {
    name: "location",
    label: "Location",
    align: "left",
    field: "location",
    sortable: true,
  },
  {
    name: "personIncharge",
    label: "Person In-charge",
    align: "left",
    field: (row) => (row.employees ? formatFullname(row.employees) : "No Person in Charge"),
  },
  {
    name: "phone",
    label: "Phone",
    align: "center",
    field: "phone",
  },
  {
    name: "status",
    label: "Status",
    align: "left",
    field: "status",
  },
];

const goToWarehouse = async (warehouse) => {
  Loading.show({
    message: `Opening ${warehouse.name}...`,
    spinnerColor: "white",
  });
  try {
    await router.push({
      name: "WarehouseDetail",
      params: {
        warehouse_id: warehouse.id,
        warehouse_name: warehouse.name || "Unknown Warehouse",
      },
    });
  } finally {
    Loading.hide();
  }
};
</script>

<style scoped>
.warehouse-table {
  border-radius: 12px;
  overflow: hidden;
}

.gradient-header {
  background: linear-gradient(135deg, #155e75, #1e293b);
}

.warehouse-link {
  cursor: pointer;
  color: #155e75;
  text-decoration: none;
  transition: all 0.2s ease;

  &:hover {
    color: #0e7490;
    text-decoration: underline;
  }
}

.editable-cell {
  position: relative;
  transition: background-color 0.2s ease;

  .edit-hint {
    opacity: 0;
    transition: opacity 0.2s ease;
  }

  &:hover .edit-hint {
    opacity: 0.8;
  }
}

.spinner-wrapper {
  min-height: 40vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.data-error {
  min-height: 40vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.search-input {
  width: 100%;
  max-width: 500px;
}

:deep(.q-field--outlined .q-field__control) {
  border-radius: 28px;
  background: white;
}

:deep(.q-field--outlined .q-field__control:before) {
  border: 1px solid #333 !important;
  opacity: 1 !important;
}

:deep(.q-table__card) {
  border-radius: 12px;
}

:deep(.q-table tbody tr:hover) {
  background-color: #f8fafc !important;
}
</style>
