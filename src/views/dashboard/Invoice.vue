<template>
    <div class="page-invoice">
        <nav class="breadcrumb" aria-label="breadcrumbs">
            <ul>
                <li><router-link to="/dashboard">Dashboard</router-link></li>
                <li><router-link to="/dashboard/invoices">Invoices</router-link></li>
                <li class="is-active"><router-link :to="{ name: 'Invoice', params: { id: invoice.id }}" aria-current="true">{{ invoice.client_name }}</router-link></li>
            </ul>
        </nav>

        <div class="columns is-multiline">
            <div class="column is-12">
                <h1 class="title">Invoice - {{ invoice.invoice_number }}</h1>
            </div>

            <div class="buttons">
                <button @click="getPdf()" class="button is-dark">Download PDF</button>

                <template v-if="!invoice.is_credit_for && !invoice.is_credited">
                    <button @click="setAsPaid()" class="button is-success" v-if="!invoice.is_paid">Set As Paid</button>
                    <button @click="createCreditNote()" class="button is-danger" v-if="!invoice.is_paid">Credit Invoice</button>
                </template>
            </div>

            <div class="column is-12 mb-4">
                <div class="box">
                    <h3 class="is-size-4 mb-5">Client</h3>

                    <p><strong>{{ invoice.client_name }}</strong></p>

                    <p v-if="invoice.client_address1">{{ invoice.client_address1 }}</p>
                    <p v-if="invoice.client_address2">{{ invoice.client_address2 }}</p>
                    <p v-if="invoice.client_city">{{ invoice.client_city }}</p>
                    <p v-if="invoice.client_state">{{ invoice.client_state }}</p>
                    <p v-if="invoice.client_zipcode">{{ invoice.client_zipcode }}</p>
                    <p v-if="invoice.client_country">{{ invoice.client_country }}</p>
                </div>
            </div>

            <div class="column is-12 mb-4">
                <div class="box">
                    <h3 class="is-size-4 mb-5">Items</h3>

                    <table class="table is-fullwidth">
                        <thead>
                            <tr>
                                <th>Title</th>
                                <th>Quantity</th>
                                <th>Tax Rate</th>
                                <th>Total</th>
                            </tr>
                        </thead>

                        <tbody>
                            <tr
                                class="item"
                                v-for="item in invoice.items"
                                v-bind:key="item.id"
                            >

                                <td>{{ item.title }}</td>
                                <td>{{ item.quantity }}</td>
                                <td>{{ item.tax_rate }}</td>
                                <td>{{ getItemTotal(item) }}</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <div class="column is-12">
                <div class="box">
                    <h3 class="is-size-4 mb-5">Summary</h3>

                    <div class="columns">
                        <div class="column is-6">
                            <p><strong>Net Amount</strong>: {{ invoice.net_amount }}</p>
                            <p><strong>Tax Amount</strong>: {{ invoice.tax_amount }}</p>
                            <p><strong>Gross Amount</strong>: {{ invoice.gross_amount }}</p>
                            <p><strong>Bank Account</strong>: {{ invoice.bankaccount }}</p>
                        </div>

                        <div class="column is-6">
                            <p><strong>Our Reference</strong>: {{ invoice.sender_reference }}</p>
                            <p><strong>Client Reference</strong>: {{ invoice.client_contact_reference }}</p>
                            <p><strong>Due Date</strong>: {{ invoice.get_due_date_formatted }}</p>
                            <p><strong>Status</strong>: {{ getStatusLabel() }}</p>
                            <p><strong>Invoice Type</strong>: {{ getInvoiceType() }}</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import axios from 'axios'
import { toast } from 'bulma-toast'
const fileDownload = require('js-file-download')

export default {
    name: 'Invoice',
    data() {
        return {
            invoice: {},
            items: []
        }
    },
    mounted() {
        this.getInvoice()
    },
    methods: {
        getInvoice() {
            const invoiceID = this.$route.params.id

            axios
                .get(`/api/v1/invoices/${invoiceID}`)
                .then(response => {
                    this.invoice = response.data
                })
                .catch(error => {
                    console.log("Error: ", JSON.stringify(error))
                })
        },
        getPdf() {
            const invoiceID = this.$route.params.id

            axios
                .get(`/api/v1/invoices/${invoiceID}/generate_pdf/`, {
                    responseType: 'blob'
                }).then(response => {
                    fileDownload(response.data, `invoice_${invoiceID}.pdf`);
                }).catch(error => {
                    console.log("Get PDF Error: ", error);
                })

        },
        getStatusLabel() {
            if (this.invoice.is_paid) {
                return 'Is Paid'
            } else {
                return 'Is Not Paid'
            }
        },

        getInvoiceType() {
            if (this.invoice.invoice_type === 'credit_note') {
                return 'Credit Note'
            } else {
                return 'Invoice'
            }
        },

        getItemTotal(item) {
            const unit_price = item.unit_price
            const quantity = item.quantity
            const total = item.net_amount + (item.net_amount + (item.tax_rate / 100))

            return parseFloat(total).toFixed(2)
        },
        async setAsPaid() {
            this.invoice.is_paid = true

            let items = this.invoice.items

            delete this.invoice['items']

            await axios
                .patch(`/api/v1/invoices/${this.invoice.id}/`, this.invoice)
                .then(response => {
                    toast({
                        message: 'Payment applied successfully',
                        type: 'is-success',
                        dismissible: true,
                        pauseOnHover: true,
                        duration: 2000,
                        position: 'top-right',
                    })
                })
                .catch(error => {
                    console.log(JSON.stringify(error))
                })

            this.invoice.items = items
        },
        async createCreditNote() {
            this.invoice.is_credited = true

            let items = this.invoice.items

            delete this.invoice['items']

            await axios
                .patch(`/api/v1/invoices/${this.invoice.id}/`, this.invoice)
                .then(response => {
                    toast({
                        message: 'Credit Note Created Successfully',
                        type: 'is-success',
                        dismissible: true,
                        pauseOnHover: true,
                        duration: 2000,
                        position: 'top-right',
                    })
                })
                .catch(error => {
                    console.log(JSON.stringify(error))
                })
            this.invoice.items = items

            let creditNote = this.invoice
            creditNote.is_credit_for = this.invoice.id
            creditNote.is_credited = false
            creditNote.invoice_type = 'credit_note'

            delete creditNote['id']

            await axios
                    .post(`api/v1/invoices/`, creditNote)
                    .then(response => {
                        toast({
                            message: 'Credit Note Created Successfully',
                            type: 'is-success',
                            dismissible: true,
                            pauseOnHover: true,
                            duration: 2000,
                            position: 'top-right',
                        })

                        this.$router.push('/dashboard/invoices')
                    })
                    .catch(error => {
                        toast({
                            message: `Error: ${JSON.stringify(error)}`,
                            type: 'is-error',
                            dismissible: true,
                            pauseOnHover: true,
                            duration: 2000,
                            position: 'top-right',
                        })
                        console.log("Error: ", JSON.stringify(error))
                    })

        }
    }
}
</script>