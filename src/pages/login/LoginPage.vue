<template>
  <!-- <div>
    <q-btn @click="checkDevice"> Check Device UUID </q-btn>
    <p v-if="uuid">Device UUID: {{ uuid }}</p>
  </div> -->
  <q-card
    class="my-card q-pa-md q-ma-lg"
    style="
      width: 430px;
      max-width: 90%;
      height: 500px; /* Set a fixed height */
      border-radius: 16px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    "
  >
    <q-card-section class="q-pa-sm text-center">
      <div class="text-h5 text-red-6 q-mb-sm">
        <img src="../../assets/GB_LOGO.png" class="logo" />
      </div>
      <div class="text-caption text-grey-8 q-mb-sm">Please log in to continue.</div>
    </q-card-section>

    <!-- <q-card-section>
      <div v-if="machineId" class="q-mt-md">
        <q-chip label="UUID" icon="fingerprint" />
        <div class="text-body1 q-mt-sm">{{ machineId }}</div>
      </div>
      <div v-else class="q-mt-md text-caption">Fetching UUID...</div>
    </q-card-section> -->

    <q-card-section class="q-mt-sm flex-grow-1">
      <q-form @submit="login">
        <div class="q-gutter-y-sm">
          <q-input
            v-model="email"
            outlined
            placeholder="Email"
            dense
            autofocus
            required
            class="input-dynamic"
          />
          <q-input
            v-model="password"
            outlined
            placeholder="Password"
            :type="isPwd ? 'password' : 'text'"
            dense
            required
            class="input-dynamic"
          >
            <template v-slot:append>
              <q-icon
                :name="isPwd ? 'visibility_off' : 'visibility'"
                @click="isPwd = !isPwd"
                class="cursor-pointer"
                style="color: #9e9e9e"
              />
            </template>
          </q-input>
        </div>
        <div class="q-my-md text-center">
          <q-btn
            type="submit"
            color="red-6"
            label="Login"
            class="q-mt-sm"
            dense
            :loading="loading"
            :disable="!formIsValid"
            style="width: 100%; max-width: 350px; border-radius: 8px"
          />
        </div>
      </q-form>
    </q-card-section>
  </q-card>
</template>

<script setup>
/* eslint-disable no-console */
import { ref, computed, onMounted } from "vue";
//uncomment this if you are using electron
import { Device } from "@capacitor/device";
import { Notify, useQuasar, Loading } from "quasar";
import { useRouter } from "vue-router";
import axios, { api } from "src/boot/axios";

// const uuid = ref("91c61eefafeaedb3e9cf16507aa391148fab7d8a42c155e4c51d0a1bedb9d12c"); // super admin
// const uuid = ref(
//  "91c61eefafeaedb3e9cf16507aa391148fab7d8a42c155e4c51d0a1bedb9d12c"
// ); //laptop / warehouse
//  const uuid = ref("b76baeef9c2aef9a"); // Endrina Branch ID 6
// const uuid = ref("51fdb5e7a1d6079a"); // Endrina Branch ID 6
const uuid = ref("e31eaea24d126881"); // Warehouse Endrina
// const uuid = ref("nulll"); // Brgy. 6  Branch

// const uuid = ref("victorias1"); // victorias
// const uuid = ref("707b814b9877bcb4"); // ronADD

//========================================================//
// Method to get UUID from Electron using node-machine-id //
//                     ELECTRON ONLY                      //
//========================================================//
//======= Use this code for building electron and ========//
//==== if you've develop this project to  mobile app =====//
//================= comment this out =====================//
//========================================================//

// const getUUID = async () => {
//   if (window.require) {
//     try {
//       // Import `node-machine-id` using `window.require`
//       const { machineId } = window.require("node-machine-id");

//       // Fetch UUID using `machineId` function
//       uuid.value = await machineId();
//     } catch (error) {
//       console.error("Error fetching machine UUID:", error);
//     }
//   } else {
//     console.warn("Electron not available.");
//   }
// };
// onMounted(() => {
//   getUUID();
// });

//=======================================================//
//======= Use this code for building electron and =======//
//==== if you've develop this project to  mobile app ====//
//================== comment this out ===================//
//=======================================================//

const isPwd = ref(true);
const email = ref("");
const password = ref("");
// const uuid = ref("");
const loading = ref(false);

const formIsValid = computed(() => email.value !== "" && password.value !== "");

const quasar = useQuasar();
const router = useRouter();
const activeMenuItem = ref("");
//==========================================================//
//                       ANROID APP                         //
//==========================================================//
//======= Use this code for building android app and =======//
//==== if you've develop this project to  desktop app ======//
//=================== comment this out =====================//
//==========================================================//
//

// const checkDevice = async () => {
//   try {
//     const id = await Device.getId();
//     // const info = await Device.getInfo();
//     uuid.value = id.identifier;
//     //  {
//     //   deviceInfo: info,
//     //   id: id,
//     // }; // Store the UUID in the reactive variable
//     console.log("Device UUID:", uuid.value); // Log the UUID
//   } catch (error) {
//     console.error("Error fetching device UUID:", error);
//   }
// };

// onMounted(() => {
//   checkDevice();
// });

//===========================================================//
//======= Use this code for building android app ============//
//==== and if you've develop this project to desktop app ====//
//===================== comment this out ====================//
//===========================================================//

const login = async () => {
  Loading.show();
  try {
    const response = await api.post("/api/login", {
      uuid: uuid.value,
      email: email.value,
      password: password.value,
      // uuid: machineId.value,
    });

    localStorage.setItem("token", response.data.token);
    localStorage.setItem("token_created_at", Date.now().toString());
    localStorage.setItem("role", response.data.role);
    localStorage.setItem("uuid", response.data.device.uuid);
    localStorage.setItem("reference_id", response.data.device.reference_id);

    const device = response.data.device;

    // Determine the correct key based on designation
    const storageKey = device.designation === "branch" ? "branch_id" : "warehouse_id";

    // Store the reference_id with the correct key
    localStorage.setItem(storageKey, device.reference_id);

    const role = response.data.role;
    if (role === "Admin" || role === "Super Admin") {
      // Determine default menu item based on role authority
      const defaultActiveMenu = role === "Super Admin" ? "dashboard" : "raw_materials";
      let storedActiveMenuItem = localStorage.getItem("activeMenuItem");

      // Ensure standard Admins are not assigned the dashboard active menu item
      if (role !== "Super Admin" && storedActiveMenuItem === "dashboard") {
        storedActiveMenuItem = "raw_materials";
      }

      const finalActiveMenu = storedActiveMenuItem || defaultActiveMenu;
      localStorage.setItem("activeMenuItem", finalActiveMenu);
      activeMenuItem.value = finalActiveMenu;

      const path = `/admin/${finalActiveMenu}`;

      // Navigate to the stored path or new path
      await router.push(path);
      Notify.create({
        type: "positive",
        message: response.data.message || "Login successful!",
        // position: "top",
        setTimeout: 5000,
      });
    } else if (role === "Supervisor") {
      await router.push("/supervisor");
    } else if (role === "Baker") {
      await router.push("/branch/baker");
    } else if (role === "Cake Maker") {
      await router.push("/branch/cake_maker/raw_materials");
    } else if (role === "Cashier" || role === "Sales Clerk") {
      await router.push("/branch/sales_lady/products");
    } else if (role === "Scaler") {
      await router.push("/warehouse");
    }
    // else if (role === "Supervisor") {
    //   await router.push("/supervisor/reports");
    // }
  } catch (error) {
    console.error("Error during login:", error);

    if (error.response && (error.response.status === 403 || error.response.status === 401)) {
      const title = error.response.status === 403 ? "Access Denied" : "Login Failed";
      const errMsg = error.response.data?.message || "Incorrect email or password";
      quasar.dialog({
        title: title,
        message: errMsg,
        ok: {
          color: "primary",
          label: "Close"
        }
      });
      return;
    }

    const errorMsg = error.message || "Unknown error";
    const status = error.response?.status ? ` (Status: ${error.response.status})` : "";
    const responseData = error.response?.data
      ? typeof error.response.data === "object"
        ? JSON.stringify(error.response.data, null, 2)
        : error.response.data
      : "No response body from server.";
    const baseURLUsed = api.defaults.baseURL || "undefined";

    quasar.dialog({
      title: "Login Connection Error",
      message: `
        <div class="text-subtitle2 text-negative q-mb-sm"><strong>Error:</strong> ${errorMsg}${status}</div>
        <div class="text-caption q-mb-xs"><strong>Base URL:</strong> ${baseURLUsed}</div>
        <div class="text-caption"><strong>Response Data:</strong></div>
        <pre style="white-space: pre-wrap; font-size: 11px; background: #f5f5f5; padding: 8px; border-radius: 4px; max-height: 150px; overflow-y: auto;">${responseData}</pre>
      `,
      html: true,
      ok: {
        color: "primary",
        label: "Close"
      }
    });

    const errorDisplay =
      error.response?.data?.message || "Login failed. Incorrect email & password.";
    Notify.create({
      type: "negative",
      message: errorDisplay,
    });
  } finally {
    Loading.hide();
  }
};
</script>

<style scoped>
.my-card {
  background-color: #ffffff;
  animation: mymove 2s infinite;
}

.logo {
  width: 150px;
  height: auto;
  max-width: 100%;
}

.input-dynamic {
  transition: all 0.3s ease;
}

@media (max-height: 600px) {
  .my-card {
    height: 90vh; /* Make card responsive when screen height is small */
  }
  .input-dynamic {
    font-size: 14px;
    padding: 8px 12px;
  }
}

@keyframes mymove {
  50% {
    box-shadow: 10px 20px 30px rgb(254, 154, 154);
  }
}
</style>
