<script setup>
import { ref, computed, onMounted } from 'vue';
import AddTransaction from './components/AddTransaction.vue';
import Balance from './components/Balance.vue';
import Header from './components/Header.vue';
import IncomeExpenses from './components/IncomeExpenses.vue';
import TransactionList from './components/TransactionList.vue';
import { useToast  } from 'vue-toastification';

const transactions = ref([])

const toast = useToast();

//Get Total
const total = computed(() => {
  return transactions.value.reduce((acc, curr) => {
    return acc + curr.amount
  }, 0).toFixed(2)
})

//Get income
const income = computed(() => {
  return transactions.value
    .filter((transaction) => transaction.amount > 0)
    .reduce((acc, curr) => {
      return acc + curr.amount
    }, 0).toFixed(2)
})

//Get Expenses
const expenses = computed(() => {
  return transactions.value
    .filter((transaction) => transaction.amount < 0)
    .reduce((acc, curr) => {
      return acc + curr.amount
    }, 0).toFixed(2)
})

const handleTransaction = (data) => {
  transactions.value.push({
    id: generateId(),
    text: data.text,
    amount: data.amount
  })

  //Save to local storage
  saveTransactionToLocalStorage();
  toast.success("Transaction added successfully!")
}

//generate unique id
const generateId = () => {
  return Math.floor(Math.random() * 1000000)
}

//Delete transaction
const handleDeleteTransaction = (id) => {
  transactions.value = transactions.value.filter((transaction) => transaction.id !== id)
  //Save to local storage
  saveTransactionToLocalStorage()
  toast.success("Transaction deleted!")
  
}

onMounted(() => {
  const savedTransactions = JSON.parse(localStorage.getItem("transactions"))

  if(savedTransactions) {
    transactions.value = savedTransactions
  }
})

//save to local storage
const saveTransactionToLocalStorage = () => {
  localStorage.setItem("transactions", JSON.stringify(transactions.value))
}
</script>

<template>
  <Header />
  <div class="container">
    <Balance :total="+total"/>
    <IncomeExpenses :income="+income" :expenses="+expenses" />
    <TransactionList :transactions="transactions" @transaction-deleted="handleDeleteTransaction" />
    <AddTransaction @transaction-submitted="handleTransaction" />
  </div>
</template>