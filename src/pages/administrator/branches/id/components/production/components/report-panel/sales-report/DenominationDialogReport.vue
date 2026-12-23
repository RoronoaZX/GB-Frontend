<template>
  <q-dialog 
    ref="dialogRef"
    @hide="onDialogHide"
    transition-show="scale"
    transition-hide="scale"
  >
    <q-card class="denomination-dialog">

      <!-- ================= HEADER ================= -->
       <q-card-section class="denomination-header">

        <div class="row items-center justify-between no-wrap">

          <div class="row items-center no-wrap">

            <div class="header-icon">
              <q-icon 
                name="account_balance_wallet"
                size="32px"
              />
            </div>

            <div class="header-divider"></div>

            <div>
              <div class="text-h5 text-weight-bold">
                Denomination report
              </div>

              <div class="header-subtitle">
                Cash Breakdown & Summary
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
            <q-tooltip class="bg-blue-grey-9">
              Close
            </q-tooltip>
          </q-btn>

        </div>

       </q-card-section>

       <!-- ================= CONTENT ================= -->
       <q-card-section class="denomination-content">

         <div class="denomination-grid">

        <!-- ================= BILLS ================= -->

          <div class="denomination-column">

            <div class="section-heading">

              <div class="section-icon bills-icon">
                <q-icon name="payments" size="23px" />
              </div>

              <div>
                <div class="text-subtitle1 text-weight-bold">
                  Paper Bills 
                </div>

                <div class="section-caption">
                  Philippine Peso Bills
                </div>
              </div>

            </div>

            <div class="denomination-list">

              <div
                v-for="item in billDenominations"
                :key="item.key"
                class="denomination-row"
              >
                
              <div class="denomination-info">

                <div class="denomination-icon bills-icon">
                  <q-icon 
                    name="payments"
                    size="21px"
                  />
                </div>

                <div class="denomination-label">
                  {{ item.label }}
                </div>

              </div>

              <!-- ONLY THE QUANTITY IS EDITABLE -->
               <div class="quantity-badge">

                <span class="quantity-value">

                  {{ item.count }}

                  <q-icon 
                    name="edit"
                    size="13px"
                    class="quantity-edit-icon"
                  />

                  <q-popup-edit
                    v-model="editableDenominations[item.key]"
                    buttons
                    persistent
                    label-set="Save"
                    label-cancel="Cancel"
                    anchor="bottom right"
                    self="top right"
                    :validate="validateQuantity"
                    @save="onQuantitySave"
                  >
                    <template v-slot="scope">
                      
                      <div class="denomination-popup">
                        
                        <div class="popup-heading">
                          <q-icon 
                            name="payments"
                            size="20px"
                          />

                          <span>Update Quantity</span>
                        </div>

                        <div class="popup-label">
                          {{ item.label }}
                        </div>

                        <q-input 
                          v-model.number="scope.value"
                          type="number"
                          outlined
                          dense
                          autofucus
                          min="0"
                          step="1"
                          hide-bottom-space
                          input-class="text-center text-weight-bold"
                          class="popup-input"
                          @keyup.enter="scope.set"
                        />

                          <div class="popup-hint">
                            Enter the number of bills
                          </div>

                      </div>

                    </template>

                  </q-popup-edit>
                  
                </span>

               </div>

              </div>

            </div>

          </div>

          <!-- ================= COINS ================= -->
           <div class="denomination-column coins-column">

            <div class="section-heading">

              <div class="section-icon coins-icon">
                <q-icon name="toll" size="23px"/>
              </div>

              <div>
                <div class="text-subtitle1 text-weight-bold">
                  Coins
                </div>

                <div class="section-caption">
                  Philippine Peso Coins
                </div>
              </div>

            </div>

            <div class="denomination-list">

              <div 
                v-for="item in coinDenominations"
                :key="item.okay"
                class="denomination-row"
              >

                <div class="denomiantion-info">

                  <div class="denomination-icon coins-icon">
                    <q-icon
                      name="toll"
                      size="21px"
                    />
                  </div>

                  <div class="denomination-label">
                    {{ item.label }}
                  </div>

                </div>

                <!-- ONLY THE QUANTITY IS EDITABLE -->
                 <div class="quantity-badge">

                  <span class="quantity-value">

                    {{ item.count }}

                    <q-icon 
                      name="edit"
                      size="13px"
                      class="quantity-edit-icon"
                    />

                    <q-popup-edit
                      v-model="editableDenominations[item.key]"
                      buttons
                      persistent
                      label-set="Save"
                      label-cancel="Cancel"
                      anchor="bottom right"
                      self="top right"
                      :validate="validateQuantity"
                      @save="onQuantitySave"
                    >

                      <template v-slot="scope">
                        
                        <div class="denomination-popups">

                          <div class="popup-heading">
                            <q-icon
                              name="toll"
                              size="20px"
                            />

                            <span>Update Quantity</span>
                          </div>

                          <q-input 
                            v-model.number="scope.value"
                            type="number"
                            outlined
                            dense
                            autofucus
                            min="0"
                            step="1"
                            hide-bottom-space
                            input-class="text-center text-weight-bold"
                            class="popup-input"
                            @keyup.enter="scope.set"
                          />

                          <div class="popup-hint">
                            Enter the number of coins.
                          </div>

                        </div>

                      </template>

                    </q-popup-edit>

                  </span>

                 </div>
                
              </div>

            </div>
            
           </div>

        </div>

       </q-card-section>

       <!-- ================= TOTAL FOOTER ================= -->
       <q-card-section class="denomination-footer">

          <div class="total-container">
            
            <div class="total-icon">
              <q-icon
                name="functions"
                size="30px"
              />
            </div>

            <div class="total-divider"></div>

            <div class="total-label">
              Overall Total Denomination
            </div>

            <q-space />

            <div class="total-amount">
              {{ formatPrice(totalDenomination) }}
            </div>

          </div>

       </q-card-section>


    </q-card>
  </q-dialog>
</template>

<script setup>
import { ref, computed, watch } from "vue"
import { Notify, useDialogPluginComponent } from "quasar";
import { typographyFormat} from "src/composables/typography/typography-format";

const { formatPrice } = typographyFormat();

const { dialogRef, onDialogHide } = useDialogPluginComponent();

defineEmits([
  ...useDialogPluginComponent.emits
])

// =====================================================
// PROPS
// =====================================================

const props = defineProps({
  reports: {
    type: Array,
    default: () => []
  },
});

// =====================================================
// DENOMINATION VALUES
// =====================================================

const denominationValues = {
  oneThousandBills: 1000,
  fiveHundredBills: 500,
  twoHundredBills: 200,
  oneHundredBills: 100,
  fiftyBills: 50,
  twentyBills: 20,

  twentyCoins: 20,
  tenCoins: 10,
  fiveCoins: 5,
  oneCoins: 1,

  twentyFiveCents: 0.25,
}

// =====================================================
// EDITABLE DENOMINATION DATA
// =====================================================

const editableDenominations = ref({})

// Initialize editable values from the report.
const initializeDenominations = (report = {}) => {

  const data = {};
  
  Object.keys(denominationValues).forEach((key) => {

    const value = Number(report[key] ?? 0);

    data[key] = (
      Number.isFinite(value) &&
      Number.isInteger(value) &&
      value >= 0
    )
      ? value
      : 0
  });

  editableDenominations.value = data
}

// Watch incoming report data.
watch(
  () => props.reports,
  (reports) => {
    initializeDenominations(reports?.[0] || {})
  },
  {
    immediate: true,
    deep: true
  }
)

// =====================================================
// DENOMINATION REPORT
// =====================================================

const denominationReports = computed(() => {
  return editableDenominations.value
});

// =====================================================
// VALIDATION
// =====================================================

const validateQuantity = (value) => {

  const quantity = Number(value);

  return (
    value !== null &&
    value !== "" &&
    Number.isFinite(quantity) &&
    Number.isInteger(quantity) &&
    quantity >= 0
  )
}

// =====================================================
// QUANTITY SAVE
// =====================================================

const onQuantitySave = (value, initialValue) => {

  const quantity = Number(value);

  if (!validateQuantity(quantity)) {

    Notify.create({
      type: "negative",
      message: "Please enter a valid whole number.",
      position: "top",
      timeout: 2500
    })

    return
  }

  // The q-popup-edit v-model has already updated
  // the corresponding denomination field.

  Notify.create({
    type: "positive",
    message: "Denomination quantity updated.",
    position: "top",
    timeout: 1200
  })
}

// =====================================================
// BILLS
// =====================================================

const billDenominations = computed(() => [

{
  key: "oneThousandBills",
  label: "₱1,000 Bills",
  count: denominationReports.value.oneThousandBills ?? 0
},

{
  key: "fiveHundredBills",
  label: "₱500 Bills",
  count: denominationReports.value.fiveHundredBills ?? 0
},

{
  key: "twoHundredBills",
  label: "₱200 Bills",
  count: denominationReports.value.twoHundredBills ?? 0
},

{
  key: "oneHundredBills",
  label: "₱100 Bills",
  count: denominationReports.value.oneHundredBills ?? 0
},

{
  key: "fiftyBills",
  label: "₱50 Bills",
  count: denominationReports.value.fiftyBills ?? 0
},

{
  key: "twentyBills",
  label: "₱20 Bills",
  count: denominationReports.value.twentyBills ?? 0
},


])


// =====================================================
// COINS
// =====================================================

const coinDenominations = computed(() => [

  {
    key: "twentyCoins",
    label: "₱20 Coins",
    count: denominationReports.value.twentyCoins ?? 0
  },

  {
    key: "tenCoins",
    label: "₱10 Coins",
    count: denominationReports.value.tenCoins ?? 0
  },

  {
    key: "fiveCoins",
    label: "₱5 Coins",
    count: denominationReports.value.fiveCoins ?? 0
  },

  {
    key: "oneCoins",
    label: "₱1 Coins",
    count: denominationReports.value.oneCoins ?? 0
  },

  {
    key: "twentyFiveCents",
    label: "25 Cents",
    count: denominationReports.value.oneCoins ?? 0
  },
])


  // =====================================================
  // TOTAL DENOMINATION COMPUTATION
  // =====================================================

  const totalDenomination = computed(() => {

    return Object.entries(denominationValues).reduce(
      (sum, [key, value]) => {

        const count = Number(
          denominationReports.value[key] ?? 0
        );

        return sum + (
          Number.isFinite(count) && count >= 0
          ? count
          : 0
        ) * value
      }, 
      0
    );
  });

</script>

<style lang="scss" scoped>

// =====================================================
// MAIN DIALOG
// =====================================================

.denomination-dialog {
  width: 920px;
  max-width: calc(100vw - 32px);

  border-radius: 20px;
  overflow: hidden;

  background: #ffffff;

  box-shadow:
    0 18px 55px rgba(15, 42, 90, 0.20),
    0 4px 15px rgba(15, 42, 90, 0.08)
}

// =====================================================
// HEADER
// =====================================================

.denomination-header {
  padding: 25px 30px;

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

    position: relative;
    overflow: hidden;
}

.header-icon {
  width: 58px;
  height: 58px;

  display: flex;
  align-items: center;
  justify-content: center;

  border-radius: 16px;

  color: white;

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
// CONTENT
// =====================================================

.denomination-content {
  padding: 30px;
  background: #f9fbff;
}

.denomination-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

.denomination-column {
  min-width: 0;
}

.coins-column {
  padding-left: 30px;
  border-left: 1px solid #e0e8f5;
}

// =====================================================
// SECTION HEADINGS
// =====================================================

.section-heading {
  display: flex;
  align-items: center;
  gap: 13px;

  margin-bottom: 18px;
}

.section-icon {
  width: 46px;
  height: 46px;

  display: flex;
  align-items: center;
  justify-content: center;

  border-radius: 14px;
}

.bills-icon {
  color: #1762c5;
  background: #e7f0ff;
}

.coins-icon {
  color: #b7791f;
  background: #fff2dc;
}

.section-caption {
  font-size: 11px;
  color: #8491a6;
  letter-spacing: 0.4px;
}

// =====================================================
// DENOMINATION ROWS
// =====================================================

.denomination-list {
  display: flex;
  flex-direction: column;
}

.denomination-row {
  display: flex;
  align-items: center;
  justify-content: space-between;

  min-height: 65px;

  padding: 8px 0;

  border-bottom: 1px solid #e8edf5;

  transition: background 0.2s ease;

  &:hover {
    background: rgba(222, 234, 255, 0.35);
  }

  &:last-child {
    border-bottom: none;
  }
}

.denomination-info {
  display: flex;
  align-items: center;
  gap: 13px;

  min-width: 0;
}

.denomination-icon {
  width: 43px;
  height: 43px;

  flex-shrink: 0;

  display: flex;
  align-items: center;
  justify-content: center;

  border-radius: 12px;

}

.denomination-label {
  font-size: 15px;
  font-weight: 600;
  color: #243b60;
}

// =====================================================
// QUANTITY BADGE
// =====================================================

.quantity-badge {
  min-width: 65px;
  min-height: 42px;

  padding: 9px 16px;

  display: flex;
  align-items: center;
  justify-content: center;

  border-radius: 12px;

  background: #e9f0fc;

  color: #12458f;

  font-size: 17px;
  font-weight: 800;

  font-variant-numeric: tabular-nums;

  transition: background 0.2s ease;
}

// =====================================================
// QUANTITY EDIT FIELD
// =====================================================

.quantity-value {
  display: inline-flex;
  align-items: center;
  justify-content: center;

  gap: 5px;

  cursor: pointer;

  transition: color 0.2s ease;

  &:hover {
    color: #087be0;
  }

  &:hover .quantity-edit-icon {
    opacity: 1;
    transform: scale(1.1);
  }
}

.quantity-edit-icon {
  color: #1762c5;

  opacity: 0.35;

  transition: all 0.2s ease;
}

// =====================================================
// POPUP EDIT DESIGN
// =====================================================

.denomination-popup {
  width: 245px;

  padding: 14px;
}

.popup.heading {
  display: flex;
  align-items: center;
  gap: 9px;

  color: #1250a7;

  font-size: 14px;
  font-weight: 800;

  margin-bottom: 13px;
}

.popup-label {
  margin-bottom: 10px;

  color: #64748b;

  font-size: 12px;
  font-weight: 600;
}

.popup-input {
  width: 100%;

  :deep(.q-field__control) {
    min-height: 44px;

    border-radius: 10px;

    background: #f7faff;
  }

  :deep(.q-field__native) {
    color: #12458f;

    font-size: 20px;
    font-weight: 800;

    text-align: center;

    font-variant-numeric: tabular-nums;
  }

  :deeep(.q-field__control:before) {
    border-color: #b8cbea;
  }

  :deep(.q-field__control:hover:before) {
    border-color: #1762c5;
  }

  :deep(.q-field--focused .q-field__control:after) {
    border-color: #1762c5;
  }
}

.popup-hint {
  margin-top: 9px;

  color: #94a3b8;

  font-size: 10px;
}

// =====================================================
// TOTAL FOOTER
// =====================================================

.denomination-footer {
  padding: 0 30px 25px;

  background: #f9fbff;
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

  color: white;

  background: #1250a7;
}

.total-divider {
  width: 2px;
  height: 42px;

  background: #b3c9e9;
}

.total-label {
  color: #17447f;

  font-size: 15px;
  font-weight: 700;
}

.total-amount {
  padding: 12px 20px;

  border-radius: 12px;

  background: linear-gradient(
    120deg,
    #073b88,
    #1263c4
  );

  color: white;

  font-size: 21px;
  font-weight: 800;

  white-space: nowrap;

  font-variant-numeric: tabular-nums;

  box-shadow: 0 5px 12px rgba(13, 72, 150, 0.18);
}

// =====================================================
// RESPONSIVE DESIGN
// =====================================================

@media (max-width: 650px) {

  .denomination-dialog {
    max-width: calc(100vw - 20px);
    border-radius: 15px;
  }

  .denomination-header {
    padding: 18px;
  }

  .header-icon {
    width: 45px;
    height: 45px;
  }

  .header-divider {
    margin: 0 12px;
    height: 38px;
  }

  .denomination-header .text-h5 {
    font-size: 18px;
  }

  .header-subtitle {
    font-size: 9px;
  }

  .denomination-content {
    padding: 20px;
  }

  .denomination-grid {
    grid-template-columns: 1fr;
    gap: 22px;
  }

  .coins-column {
    padding-left: 0;
    padding-top: 22px;

    border-left: none;
    border-top: 1px solid #e0e8f5;
  }

  .denomination-footer {
    padding: 0 20px 20px;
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
    font-size: 20px;
  }

}



</style>