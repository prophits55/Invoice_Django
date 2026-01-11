<template>
 <div class="page-add-Invoice">
         <nav class="breadcrumb" aria-label="breadcrumbs">
            <ul>
                <li><router-link to="/dashboard">Dashboard</router-link></li>
                <li><router-link to="/dashboard/invoices">Invoices</router-link></li>
                <li class="is-active"><router-link to="/dashboard/invoices/add" aria-current="true">Add</router-link></li>
            </ul>
        </nav>

        <div class="columns is-multiline">
            <div class="column is-12">
                <h1 class="title">Add Invoice</h1>
            </div>

            <div class="column is-12">
                <h2 class="is-size-5 mb-4">Client</h2>

                <div class="select">
                    <select name="client" v-model="invoice.client">
                        <option value="">- Select Client -</option>
                        <option
                            v-for="client in clients"
                            v-bind:key="client.id"
                            v-bind:value="client"
                        >
                            {{ client.name }}
                        </option>
                    </select>
                </div>
            </div>

            <div class="box mt-4" v-if="invoice.client">
                <p><strong>{{ invoice.client.name }}</strong></p>
                <p><strong>{{ invoice.client.email }}</strong></p>
                <p><strong>{{ invoice.client.address1 }}</strong></p>
                <p><strong>{{ invoice.client.address2 }}</strong></p>
                <p><strong>{{ invoice.client.city }}</strong></p>
                <p><strong>{{ invoice.client.state }}</strong></p>
                <p><strong>{{ invoice.client.zipcode }}</strong></p>
                <p><strong>{{ invoice.client.country }}</strong></p>
            </div>

            <div class="column is-12">
                <h2 class="is-size-5 mb-4">Items</h2>

                <ItemForm
                    v-for="item in invoice.items"
                    v-bind:key="item.item_num"
                    v-bind:initialItem="item"
                    v-on:updatePrice="updateTotals"
                >
                </ItemForm>

                <button class="button is-light"@click="addItem">+</button>
            </div>

            <div class="column is-12">
                <h2 class="is-size-5 mb-4">Misc</h2>
                <div class="field">
                    <label>Due Days</label>

                    <div class="control">
                        <input type="number" class="input" v-model="invoice.due_days">
                    </div>
                </div>

                <div class="field">
                    <label>Sender Reference</label>

                    <div class="control">
                        <input type="text" class="input" v-model="invoice.sender_reference">
                    </div>
                </div>

                <div class="field">
                    <label>Bank Account</label>

                    <div class="control">
                        <input type="text" class="input" v-model="invoice.bankaccount">
                    </div>
                </div>
            </div>
        </div>

        <div class="column is-12">
            <h2 class="is-size-5 mb-4">Total</h2>

            <p><strong>Net Amount</strong>: {{ invoice.net_amount }}</p>
            <p><strong>Tax Amount</strong>: {{ invoice.tax_amount }}</p>
            <p><strong>Gross Amount</strong>: {{ invoice.gross_amount }}</p>
        </div>

        <div class="column is-12">
            <button class="button is-success" @click="submitForm">Save</button>
        </div>
 </div>

</template>

<script>
import axios from 'axios'
import { toast } from 'bulma-toast'
import ItemForm from '@/components/ItemForm.vue'

export default {
    name: 'AddInvoice',
    components: {
        ItemForm
    },
    data() {
        return {
            invoice: {
                client: '',
                items: [
                    {
                        item_num:0,
                        title: '',
                        unit_price: '',
                        quantity: 1,
                        tax_rate: 0,
                        net_amount: 0
                    }
                ],
                due_days: 31,
                net_amount: 0,
                tax_amount: 0,
                gross_amount: 0
            },
            clients: []
        }
    },
    async mounted() {
        await this.getClients()
    },
    methods: {
        getClients() {
            axios
                .get('/api/v1/clients/')
                .then(response => {
                    this.clients = response.data
                })
                .catch( error => {
                    console.log("Error: ", JSON.stringify(error))
                })
        },
        addItem() {
            this.invoice.items.push({
                item_num: this.invoice.items.length,
                title: '',
                unit_price: '',
                quantity: 1,
                tax_rate: 0,
                net_amount: 0
            })
        },
        updateTotals(changedItem) {
            let net_amount = 0
            let tax_amount = 0

            let item = this.invoice.items.filter(i => i.item_num === changedItem.item_num)

            item = changedItem

            for (let i=0; i<this.invoice.items.length; i++) {
                const tax_rate = this.invoice.items[i].tax_rate

                tax_amount += this.invoice.items[i].net_amount * (tax_rate / 100)
                net_amount += this.invoice.items[i].net_amount
            }

            this.invoice.net_amount = net_amount
            this.invoice.tax_amount = tax_amount
            this.invoice.gross_amount = net_amount + tax_amount
            this.invoice.discount_amount = 0

        },
        submitForm() {
            this.invoice.client_name = this.invoice.client.name
            this.invoice.client_email = this.invoice.client.email
            this.invoice.client_org_number = this.invoice.client.org_number
            this.invoice.client_address1 = this.invoice.client.address1
            this.invoice.client_address2 = this.invoice.client.address2
            this.invoice.client_city = this.invoice.client.city
            this.invoice.client_state = this.invoice.client.state
            this.invoice.client_zipcode = this.invoice.client.zipcode
            this.invoice.client_country = this.invoice.client.country
            this.invoice.client_contact_person = this.invoice.client.contact_person
            this.invoice.client_contact_reference = this.invoice.client.contact_reference
            this.invoice.client = this.invoice.client.id

            axios
                .post('/api/v1/invoices/', this.invoice)
                .then(response => {
                    toast({
                        message: 'The Invoice was added Successfully',
                        type: 'is-success',
                        dismissible: true,
                        pauseOnHover: true,
                        duration: 2000,
                        position: 'top-right',
                    })

                    this.$router.push('/dashboard/invoices')
                })
                .catch(error => {
                    console.log("Error: ", JSON.stringify(error))
                })
        }
    }
}
</script>

<style lang="scss">
    .select, .select select {
        width: 100%;
    }
</style>