<script>
import { h } from "vue";
import { usePage, useForm, router } from "@inertiajs/vue3";
import { DivisionTab } from "@includes";
import Select from "../../components/inputs/multiSelect/Select.vue";
import {
    Table,
    GoToButton, AddButton, DeleteButton, BlueButton,
    DatePicker, StringInput,
    DownloadIco, TextArea } from "@components";
import { DateTime } from "luxon";

export default {
    components: {
        DivisionTab,
        Table,
        GoToButton,
        DeleteButton,
        AddButton,
        BlueButton,
        DatePicker,
        DownloadIco,
        Select, StringInput, TextArea
    },

    data() {
        return {
            selectedDate: null,
            startDate: { from: DateTime.now().startOf('day'), to: null },

            searchTimeout: null,

            hovered_row_notes: null,

            form: useForm({
                from: DateTime.now().startOf('day').toFormat('yyyy-MM-dd'),
                to: null,
                worker_ids: [],
                service_ids: [],
                search: ''
            }),
        }
    },

    computed: {
        current_user:   () => usePage().props.current_user.data,
        division:       () => usePage().props.division.data,
        subscribes:     () => usePage().props.subscribes,
        workers: () => (usePage().props.workers?.data ?? []).map(worker => ({
                value: worker.id,
                label: worker.last_name + ' ' + worker.first_name?.charAt(0).toUpperCase() + '.' + worker.middle_name?.charAt(0).toUpperCase() + '.',
            })),
        services: () => (usePage().props.services?.data ?? []).map(service => ({
                value: service.id,
                label: service.name
            })),

        columns() {
            return [
                { key: "last_name", label: "Фамилия", width: "150px" },
                { key: "first_name", label: "Имя", width: "150px" },
                { key: "middle_name", label: "Отчество", width: "150px" },
                { key: ["service", "name"], label: "Услуга" },
                { key: 'comment', label: 'Комментарий гражданина', width: "300px" },
                {
                    key: "start_at",
                    label: "Дата записи",
                    splitDateTime: false,
                    width: "180px",
                },
                {
                    label: "Специалист",
                    width: "210px",
                    class: (row) => {
                        if (row.worker.deleted_at !== null)
                            return 'deleted-worker'
                    },
                    render: (row) => {
                        if (row.worker.deleted_at !== null)
                            return `${row.worker.name} (удалён)`
                        return row.worker.name
                    }
                },
                { key: "actions", label: "" },
            ];
        },
    },

    watch: {
        'form.search'() {
            clearTimeout(this.searchTimeout);

            this.searchTimeout = setTimeout(() => {
                this.applyFilters()
            }, 500)
        },
        'form.from'() {
            this.applyFilters()
        },
        'form.to'() {
            this.applyFilters()
        },
        'form.worker_ids'() {
            this.applyFilters()
        },
        'form.service_ids'() {
            this.applyFilters()
        },
    },

    methods: {
        hasDelete(subscribe) {
            if (this.getUserRole(this.current_user).code === "admin")
                return true

            if (this.getUserRole(this.current_user).code === "division_admin")
                return true

            if (this.getUserRole(this.current_user).code === "division_worker")
                return subscribe.worker.id === this.current_user.id
        },
        updateDateBetween(newDateBetween) {
            this.form.from   =   newDateBetween.from?.toFormat('yyyy-MM-dd')
            this.form.to     =   newDateBetween.to?.toFormat('yyyy-MM-dd')
        },

        applyFilters() {
            this.form
                .transform(data => ({
                    ...data,
                    from: data.from,
                    to: data.to,
                }))
                .get(route('subscribes.index', {
                    division: this.division.id,
                }), {
                    preserveState: true,
                    preserveScroll: true,
                });
        },
        resetData() {
            router.get(route('subscribes.index', {division: this.division.id}))
        },

        subscribesExport() {
            const params = {
                ...this.form,
                division: this.division.id
            };

            window.open(route('subscribes.export', {
                ...params
            }))
        },

        getRowColor(row) {
            if (row.deleted_at !== null)
                return 'deleted-row'
        },

        getUserRole(user) {
            return user.roles.find(role => role.division.id === this.division.id)?.role ?? user.roles[0].role
        },

        rowMouseEnterHandler(row){
            this.hovered_row_notes = row?.notes.length > 0 ? row.notes : null
        },
        rowMouseLeaveHandler(row){
            this.hovered_row_notes = null
        }
    },
};
</script>

<template>
    <DivisionTab current="subscribes">
        <Table
            :data="subscribes"
            :columns="columns"
            :row-class="getRowColor"
            :on-row-mouse-enter="rowMouseEnterHandler"
            :on-row-mouse-leave="rowMouseLeaveHandler"
            header="Список обращений"
        >
            <template #toolbar-left>
                <div class="filters-wrapper">
                    <DatePicker
                        :isRange="true"
                        name="date"
                        :value="startDate"
                        :showAvailable="false"
                        @update:value="updateDateBetween"
                    />
                    <Select
                        type="multi"
                        class="filter-item"
                        :options="workers"
                        name="workers"
                        :on-change="(e, v) => form.worker_ids = v"
                        labelKey="label"
                        valueKey="value"
                        :has-search="true"
                        :has-clear="true"
                        placeholder="Специалистов выбрано:"
                    />
                    <Select
                        type="multi"
                        class="filter-item"
                        :options="services"
                        name="services"
                        :on-change="(e, v) => form.service_ids = v"
                        labelKey="label"
                        valueKey="value"
                        :has-search="true"
                        :has-clear="true"
                        placeholder="Услуг выбрано:"
                    />
                    <StringInput @update:value="(val) => form.search = val" :value="form.search" name="search" placeholder="ФИО заявителя" />
                    <BlueButton :handle-click="resetData"> сбросить </BlueButton>
                </div>
            </template>
            <template #toolbar-right>
                <BlueButton :handle-click="subscribesExport">
                    <DownloadIco/>
                </BlueButton>
                <AddButton :href="route('subscribes.create', { division: division.id })" />
            </template>
            <template #actions="{ row }">
                <DeleteButton v-if="hasDelete(row)" :href="route('subscribes.destroy', {
                    division: division.id,
                    subscribe: row.id,
                })" />
                <GoToButton :href="route('subscribes.show', {
                    division: division.id,
                    subscribe: row.id,
                })
                    " />
            </template>
        </Table>

        <div v-show="hovered_row_notes" class="note-popup-wrapper">
            <div class="note-popup">
                <table>
                    <thead>
                        <tr>
                            <th> Заметка </th>
                            <th> Сотрудник </th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr v-for="noteObj in hovered_row_notes">
                            <td>
                                {{ noteObj.note }}
                            </td>

                            <td>
                                {{ noteObj.worker?.name }}
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </DivisionTab>
</template>

<style lang="sass" scoped>
.toolbar-left
    gap: 10px
    flex-wrap: wrap

    .date-picker-button
        background: blue

.note-popup-wrapper
    position: fixed
    bottom: 0
    left: 0
    display: flex
    width: 100%
    height: fit-content
    justify-content: center
    padding: 30px 60px
    z-index: 100
    pointer-events: none

    .note-popup
        width: fit-content
        max-width: 1000px
        height: fit-content
        padding: 14px 20px
        background: white
        color: var(--text-color)

        border: 1px solid #88a2ff81
        border-radius: 8px
        box-shadow: 0 4px 15px rgba(0, 0, 0, .15)

        font-size: 14px
        overflow-wrap: anywhere

        table
            border-collapse: collapse
            thead
                th:nth-child(2)
                    min-width: 150px
                    padding: 10px
                th
                    text-align: left
                    padding: 10px
            tbody
                tr
                    td
                        padding: 10px
                        border: 1px solid #ece9e7
.deleted-row
    background: #ffe3e3

.deleted-worker
    color: red

.filters-wrapper
    display: flex
    flex-wrap: wrap
    gap: 10px
    :deep(.filter-item)
        width: 300px
</style>
