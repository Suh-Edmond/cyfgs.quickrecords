<template>
  <div
    class="q-mb-md q-ml-md"
    :class="$q.platform.is.mobile ? 'q-ml-lg q-mr-md' : 'q-mr-md'"
  >
    <div class="text-left q-mt-sm">
      <label class="text-muted info"
        >{{ $t("app.warningField") }}<span class="text-red">*</span
        >{{ $t("app.fields") }}</label
      >
    </div>
    <q-form @submit="onAddPaymentItem" class="q-gutter-md q-mt-xs">
      <div>
        <label class="form_field"
          >{{ $t("app.nameLabel") }} <span class="text-red">*</span></label
        >
        <q-input
          v-model="payment_item.name"
          outlined
          dense
          type="text"
          hide-bottom-space
        />
      </div>

      <div class="flex">
        <div>
          <label class="form_field"
            >{{ $t("app.isRangeLabel") }} <span class="text-red">*</span></label
          >
        </div>
        <div class="q-gutter-sm q-ml-lg">
          <q-radio
            dense
            v-model="payment_item.is_range"
            :val="true"
            :label="$t('app.yes')"
            size="xs"
          />
          <q-radio
            dense
            v-model="payment_item.is_range"
            :val="false"
            :label="$t('app.no')"
            size="xs"
          />
        </div>
      </div>
      <div v-if="!payment_item.is_range">
        <label class="form_field"
          >{{ $t("app.amount") }} <span class="text-red">*</span></label
        >
        <q-input
          v-model="payment_item.amount"
          outlined
          dense
          type="number"
          hide-bottom-space
        />
      </div>
      <div v-if="payment_item.is_range">
        <div class="q-mb-md">
          <label class="form_field"
            >{{ $t("app.startAmountLabel") }}
            <span class="text-red">*</span></label
          >
          <q-input
            v-model="payment_item.start_amount"
            outlined
            dense
            type="number"
            hide-bottom-space
          />
          <label v-if="validateRangeAmount" class="text-red">{{
            $t("app.inValidRangeAmount")
          }}</label>
        </div>

        <div>
          <label class="form_field"
            >{{ $t("app.endAmountLabel") }}
            <span class="text-red">*</span></label
          >
          <q-input
            v-model="payment_item.end_amount"
            outlined
            dense
            type="number"
            hide-bottom-space
          />
        </div>
      </div>
      <div class="flex">
        <div>
          <label class="form_field"
            >{{ $t("app.compulsoryLabel") }}
            <span class="text-red">*</span></label
          >
        </div>
        <div class="q-gutter-sm q-ml-lg">
          <q-radio
            dense
            v-model="payment_item.compulsory"
            :val="true"
            :label="$t('app.yes')"
            size="xs"
          />
          <q-radio
            dense
            v-model="payment_item.compulsory"
            :val="false"
            :label="$t('app.no')"
            size="xs"
          />
        </div>
      </div>
      <div>
        <label class="form_field"
          >{{ $t("app.deadline") }} <span class="text-red">*</span></label
        >
        <q-input
          dense
          outlined
          v-model="payment_item.deadline"
          @input="validateDeadline()"
          hide-bottom-space
        >
          <template v-slot:append>
            <q-icon name="event" class="cursor-pointer">
              <q-popup-proxy
                ref="qDateProxy"
                transition-show="scale"
                transition-hide="scale"
              >
                <q-date
                  v-model="payment_item.deadline"
                  @input="validateDeadline()"
                >
                  <div class="row items-center justify-end">
                    <q-btn v-close-popup label="Close" color="primary" flat />
                  </div>
                </q-date>
              </q-popup-proxy>
            </q-icon>
          </template>
        </q-input>
        <label v-if="validateDeadline()" class="text-red">
          {{ $t("app.invalidDeadline") }}
        </label>
      </div>
      <div>
        <label class="form_field"
          >{{ $t("app.frequency") }} <span class="text-red">*</span></label
        >
        <q-select
          v-model="payment_item.frequency"
          outlined
          dense
          :options="frequencies"
          :label="$t('app.selectFrequency')"
          :disable="validateDisableFrequency"
          hide-bottom-space
        />
      </div>
      <div>
        <label class="form_field"
          >{{ $t("app.type") }} <span class="text-red">*</span></label
        >
        <q-select
          v-model="payment_item.type"
          outlined
          dense
          :options="payment_item_types"
          :label="$t('app.selectType')"
          @input="handlePaymentItemType()"
          :disable="validateDisableType"
          hide-bottom-space
        />
      </div>

      <!-- when the payment item type is A_MEMBER -->
      <div v-if="payment_item.type === 'A MEMBER'">
        <div v-if="references.length === 0">
          <label class="q-mt-sm form_field"
            >{{ $t("app.selectMember") }} <span class="text-red">*</span></label
          >
        </div>
        <div v-if="references.length > 0">
          <label class="q-mt-sm form_field">{{
            $t("app.selectedMember")
          }}</label>
          <div class="q-gutter-xs q-mb-lg">
            <q-btn
              color="teal"
              class="ref_btn"
              v-for="ref in references"
              :key="ref.value"
              @click="removeSelectedReference(ref)"
              size="sm"
              dense
              no-caps
              >{{ ref.label }}
              <q-icon name="clear" class="q-pl-sm close_btn"></q-icon>
              <q-tooltip>{{ $t("app.removeMemberTip") }}</q-tooltip>
            </q-btn>
          </div>
        </div>

        <q-select
          :class="references.length > 0 ? 'q-mt-lg' : ''"
          v-model="payment_item.reference"
          :options="members"
          :label="$t('app.searchMember')"
          outlined
          dense
          @input="selectMember()"
          use-input
          input-debounce="0"
          @filter="filterFn"
          clearable
          v-if="references.length === 0"
        >
          <template v-slot:append v-if="start_filtering">
            <q-spinner color="primary" size="1.2em" :thickness="5" />
          </template>

          <!-- no member found message -->
          <template v-slot:no-option>
            <q-item>
              <q-item-section class="text-grey">
                {{ $t("app.notFound") }}
              </q-item-section>
            </q-item>
          </template>
        </q-select>
      </div>

      <!-- When the type is GROUPED_MEMBERS -->
      <div v-if="payment_item.type === 'GROUPED MEMBERS'">
        <div v-if="references.length === 0">
          <label class="q-mt-sm form_field"
            >{{ $t("app.selectMembers") }}
            <span class="text-red">*</span></label
          >
        </div>
        <div v-if="references.length > 0">
          <label class="q-mt-sm form_field">{{
            $t("app.selectedMembers")
          }}</label>
          <div class="q-gutter-xs q-mb-lg">
            <q-btn
              color="teal"
              class="ref_btn"
              v-for="ref in references"
              :key="ref.value"
              @click="removeSelectedReference(ref)"
              size="sm"
              dense
              no-caps
              >{{ ref.label }}
              <q-icon name="clear" class="q-pl-xs close_btn"></q-icon>
              <q-tooltip>{{ $t("app.removeMemberTip") }}</q-tooltip>
            </q-btn>
          </div>
        </div>

        <q-select
          :class="references.length > 0 ? 'q-mt-lg' : ''"
          v-model="payment_item.reference"
          :options="members"
          :label="$t('app.searchMember')"
          multiple
          outlined
          dense
          @input="selectMember()"
          use-input
          input-debounce="0"
          @filter="filterFn"
          clearable
        >
          <template v-slot:append v-if="start_filtering">
            <q-spinner color="primary" size="1.2em" :thickness="3" />
          </template>

          <!-- no member found message -->
          <template v-slot:no-option>
            <q-item>
              <q-item-section class="text-grey">
                {{ $t("app.notFound") }}
              </q-item-section>
            </q-item>
          </template>
        </q-select>
      </div>
      <!-- END OF SELECTIONS -->

      <div class="q-mt-lg">
        <label class="form_field">{{ $t("app.description") }} </label>
        <q-input
          v-model="payment_item.description"
          outlined
          dense
          autogrow
          :placeholder="$t('app.provideDescription')"
        />
      </div>
      <div
        :class="
          $q.platform.is.desktop
            ? 'flex q-mt-lg justify-end'
            : 'q-pt-xs q-mb-lg'
        "
        v-if="$q.platform.is.desktop"
      >
        <q-btn
          class="form_button q-mr-md"
          :label="$t('app.reset')"
          :color="'primary'"
          :disabled="false"
          no-caps
          outline
          @click="resetForm"
        >
        </q-btn>
        <ButtonVue
          :label="$t('app.saveBtnLabel')"
          :loading="loading"
          color="primary"
          :disabled="validateForm"
          :no_caps="true"
        >
        </ButtonVue>
      </div>

      <div v-if="$q.platform.is.mobile" class="q-gutter-y-lg q-mb-lg q-mt-sm">
        <ButtonVue
          :label="$t('app.saveBtnLabel')"
          :loading="loading"
          color="primary"
          :disabled="validateForm"
          :no_caps="true"
          class="full-width"
        >
        </ButtonVue>

        <q-btn
          class="full-width"
          :label="$t('app.reset')"
          :color="'primary'"
          :disabled="false"
          no-caps
          outline
          @click="resetForm"
        >
        </q-btn>
      </div>
    </q-form>
  </div>
</template>
<script>
import { LocalStorage, Notify, Platform } from "quasar";
import ButtonVue from "src/components/Button.vue";
import PaymentItemMixin from "src/mixins/PaymentItemMixin.vue";
import PaymentItemMixinVue from "src/mixins/PaymentItemMixin.vue";
import memberMixin from "src/mixins/memberMixin.vue";
import moment from "moment";

export default {
  mixins: [PaymentItemMixin, PaymentItemMixinVue, memberMixin],

  mounted() {
    let heading = this.$t("app.paymentItemHeading");
    this.$emit("set-heading", heading);
    this.resetForm();
    this.$store.commit("SET_MEMBERS", []);
    this.setFormFields(this.$store.getters.getUpdatedPaymentItem);
  },

  beforeMount() {
    this.resetForm();
  },

  data() {
    return {
      loading: false,
      payment_category: {
        name: null,
        description: null,
      },
      position: "right",
      dialog: false,
      payment_item: {
        compulsory: true,
        name: null,
        description: "",
        id: null,
        payment_category_id: null,
        type: "ALL MEMBERS",
        frequency: "ONE TIME",
        amount: 0,
        reference: null,
        deadline: new Date().setDate(new Date().getDate() + 1),
        is_range: false,
        start_amount: 0,
        end_amount: 0,
      },
      payment_item_types: [
        "ALL MEMBERS",
        "A MEMBER",
        "GROUPED MEMBERS",
        "GENERAL",
      ],
      frequencies: ["YEARLY", "MONTHLY", "ONE TIME", "QUARTERLY", "GENERAL"],
      members: [],
      references: [],
      start_filtering: false,
      session_id: LocalStorage.getItem("data").current_session.id,
    };
  },
  computed: {
    validateForm() {
      return (
        this.payment_item.name === null ||
        this.payment_item.type === null ||
        this.payment_item.frequency === null ||
        this.payment_item.deadline === null ||
        (!this.payment_item.is_range && this.payment_item.amount === 0) ||
        (this.payment_item.type === "GROUPED MEMBERS" &&
          this.references.length == 0) ||
        (this.payment_item.type === "A MEMBER" &&
          this.references.length == 0) ||
        (this.payment_item.is_range &&
          (this.payment_item.start_amount === 0 ||
            this.payment_item.end_amount === 0))
      );
    },

    getUpdatedPaymentItem() {
      return this.setFormFields(this.$store.getters.getUpdatedPaymentItem);
    },

    validateDisableFrequency() {
      return (
        this.payment_item.id != null && this.payment_item.frequency != null
      );
    },

    validateDisableType() {
      return this.payment_item.id != null && this.payment_item.type != null;
    },

    getMembersFromStore() {
      let data = [];
      this.$store.getters.getMembers.forEach((member) => {
        data.push({
          label: member.name,
          value: member.id,
        });
      });

      return data;
    },

    validateRangeAmount() {
      return (
        parseInt(this.payment_item.start_amount) >
        parseInt(this.payment_item.end_amount)
      );
    },
  },

  watch: {
    getUpdatedPaymentItem() {
      if (this.$store.getters.getUpdatedPaymentItem !== null) {
        this.handlePaymentItemType();
      }
      return this.setFormFields(this.$store.getters.getUpdatedPaymentItem);
    },
  },

  methods: {
    validateDeadline() {
      return new Date() >= new Date(this.payment_item.deadline);
    },
    onAddPaymentItem() {
      let category = this.$store.getters.getCurrentPaymentCategory;
      let payload = {
        url: this.setAddUpdatePaymentItemUrl(this.payment_item, category),
        data: {
          name: this.payment_item.name,
          amount: this.payment_item.amount,
          type: this.payment_item.type.replaceAll(" ", "_"),
          amount: this.payment_item.amount,
          frequency: this.payment_item.frequency.replaceAll(" ", "_"),
          compulsory: this.payment_item.compulsory,
          description: this.payment_item.description,
          reference: this.buildStringOfReferences(this.references),
          deadline: this.payment_item.deadline,
          is_range: this.payment_item.is_range,
          start_amount: this.payment_item.start_amount,
          end_amount: this.payment_item.end_amount,
        },
        msg: this.$t("app.paymentItemSuccessMsg"),
        color: "default",
        to_on_ok: "none",
        to_on_fail: "none",
        show_feedback: true,
        error_msg: this.$t("app.defaultErrorMsg"),
        has_commit: false,
        commit: "none",
        to_be_store_data: {
          required: false,
          has_value: false,
          data: [],
        },
      };
      this.setDispatchAction(this.payment_item, payload, category);
    },

    resetForm() {
      this.payment_item.name = null;
      this.payment_item.type = "ALL MEMBERS";
      this.payment_item.amount = 0;
      this.payment_item.frequency = "ONE TIME";
      this.payment_item.reference = null;
      this.payment_item.deadline = moment(
        new Date().setDate(new Date().getDate() + 1)
      ).format("YYYY/MM/D");
      (this.payment_item.description = ""),
        (this.payment_item.compulsory = true);
      this.payment_item.id = null;
      this.payment_item.payment_category_id = null;
      this.references = [];
      this.payment_item.is_range = false;
      this.payment_item.start_amount = 0;
      this.payment_item.end_amount = 0;
      return this.payment_item;
    },

    setAddUpdatePaymentItemUrl(payment_item, category) {
      let url = "";
      if (payment_item.id === null) {
        url = `/api/protected/payment-categories/${category.id}/payment-items`;
      } else {
        url = `/api/protected/payment-categories/${category.id}/payment-items/${payment_item.id}`;
      }

      return url;
    },

    setDispatchAction(payment_item, payload, category) {
      if (payment_item.id === null) {
        this.loading = true;
        this.$store
          .dispatch("postRequest", payload)
          .then(() => {
            this.fetchPaymentItems(1, 10);
            this.resetForm();
            this.$emit("close-right-drawer");
          })
          .finally(() => {
            this.loading = false;
            this.resetForm();
            this.references = [];
          });
      } else {
        this.loading = true;
        this.$store
          .dispatch("putRequest", payload)
          .then(() => {
            this.fetchPaymentItems(1, 10);
            this.resetForm();
            this.$emit("close-right-drawer");
            this.references = [];
          })
          .finally(() => {
            this.loading = false;
            this.resetForm();
          });
      }
    },

    setFormFields(data) {
      if (data !== null) {
        (this.payment_item.name = data.name),
          (this.payment_item.payment_category_id = data.payment_category_id);
        this.payment_item.frequency = data.frequency;
        this.payment_item.description = data.description;
        this.payment_item.id = data.id;
        this.payment_item.amount = data.amount;
        this.payment_item.type = data.payment_item_type;
        this.payment_item.compulsory = data.compulsory === 1;
        this.references = this.setReferences(data.references);
        this.payment_item.deadline = data.deadline;
        this.payment_item.is_range = data.is_range === 1;
        this.payment_item.start_amount = data.start_amount;
        this.payment_item.end_amount = data.end_amount;
      }
      return this.payment_item;
    },

    handlePaymentItemType() {
      this.payment_item.reference = null;
      if (
        this.payment_item.type === "A MEMBER" ||
        (this.payment_item.type === "GROUPED MEMBERS" &&
          this.getMembersFromStore.length === 0)
      ) {
        this.getOrganisationMembers();
      }
    },

    getOrganisationMembers() {
      let organisation_id =
        LocalStorage.getItem("data").subscription.organisation.id;
      let payload = {
        url: `/api/protected/organisations/${organisation_id}/users`,
        msg: "none",
        color: "default",
        status: "none",
        error_msg: this.$t("app.defaultErrorMsg"),
        has_commit: true,
        show_feedback: false,
        show_spinner: false,
        commit: "SET_MEMBERS",
        to_be_store_data: {
          required: false,
          has_value: false,
          data: [],
        },
      };
      this.$store
        .dispatch("getRequest", payload)
        .then(() => {})
        .finally(() => {});
    },

    selectMember() {
      let selected = null;
      if (this.payment_item.type === "A MEMBER") {
        selected = JSON.parse(JSON.stringify(this.payment_item.reference));
        this.references.push({ label: selected.label, value: selected.value });
        this.payment_item.reference = null;
        this.members = this.members.filter(
          (member) => member.value !== selected.value
        );
      } else {
        selected =
          JSON.parse(JSON.stringify(this.payment_item.reference)) !== undefined
            ? JSON.parse(JSON.stringify(this.payment_item.reference))[0]
            : null;
        if (selected != null) {
          const exist = this.references.find(
            (ele) => ele.value === selected.value
          );
          if (exist === undefined) {
            this.references.push({
              label: selected.label,
              value: selected.value,
            });
            this.payment_item.reference = null;
            this.members = this.members.filter(
              (member) => member.value !== selected.value
            );
          } else {
            Notify.create({
              type: "info",
              message: this.$t("app.memberExist"),
              position: Platform.is.mobile ? "bottom" : "top-right",
            });
          }
        }
      }
      return this.members;
    },

    removeSelectedReference(ref) {
      this.references = this.references.filter(
        (reference) => reference.value !== ref.value
      );
      this.members.push(ref);
      if (this.$store.getters.getUpdatedPaymentItem != null) {
        this.removeReference(ref);
      }
      return this.references;
    },

    filterFn(val, update, abort) {
      if (val.length < 1) {
        abort();
        return;
      }
      update(() => {
        this.members = this.getMembersFromStore.filter((v) =>
          v.label.toLowerCase().includes(val.toLowerCase())
        );
        return this.members;
      });
    },

    buildStringOfReferences(references) {
      let ref_str = "";
      for (let index = 0; index < references.length; index++) {
        ref_str += references[index].value + "/";
      }
      return ref_str;
    },

    removeReference(ref) {
      let payment_item_id = this.$store.getters.getUpdatedPaymentItem.id;
      let payload = {
        url: `/api/protected/payment-items/update/reference`,
        data: {
          id: payment_item_id,
          reference_id: ref.value,
        },
        msg: ``,
        color: "default",
        to_on_ok: "none",
        to_on_fail: "none",
        show_feedback: false,
        error_msg: this.$t("app.defaultErrorMsg"),
        has_commit: false,
        commit: "none",
        to_be_store_data: {
          required: false,
          has_value: false,
          data: [],
        },
      };
      this.$store.dispatch("putRequest", payload).then(() => {});
    },

    setReferences(data) {
      let refs = [];
      data.forEach((ele) => {
        refs.push({
          label: ele.name,
          value: ele.id,
        });
      });
      return refs;
    },

    fetchPaymentItems(page, per_page) {
      let payload = {
        status: "none",
        url: `/api/protected/filter-payment-items?payment_category_id=${this.$store.getters.getCurrentPaymentCategory.id}&is_compulsory=&type=
        &frequency=&state=&page=${page}&per_page=${per_page}&sort_by=&session_id=${this.session_id}&filter=`,
        has_path_val: true,
        show_feedback: false,
        show_spinner: false,
        msg: "none",
        color: "default",
        error_msg: "default",
        commit: "SET_PAYMENT_ITEMS",
        has_commit: true,
        to_be_store_data: {
          required: true,
          has_value: false,
          data: null,
        },
      };
      this.$store.commit("SET_IS_FETCHING", true);
      this.loading = true;
      this.$store
        .dispatch("getRequest", payload)
        .then((response) => {})
        .finally(() => {
          this.$store.commit("SET_IS_FETCHING", false);
          this.loading = false;
        });
    },
  },
  components: {
    ButtonVue,
  },
};
</script>

<style scoped lang="scss">
.form_field {
  font-family: "Roboto";
  font-style: normal;
  font-weight: 500;
  font-size: 0.8rem;
  align-items: center;
  color: $grey5;
}

.info {
  color: $grey2;
  font-size: smaller;
}

.ref_btn {
  font-size: smaller;
}

.close_btn {
  font-size: 0.7rem;
}
</style>
