<template>
  <div id="app">
    <div class="container">
      <div class="top-section">
        <div class="selected-user-items"><h3>Выбранные вещи (слева):</h3>
          <div class="selected-list">
            <div v-for="(item, index) in selectedUserItems" :key="item.id" class="selected-item"> {{ index + 1 }}.
              {{ item.name }}
            </div>
            <div v-if="selectedUserItems.length === 0" class="empty-placeholder"> Выберите вещи из вашей коллекции (1-6
              шт.)
            </div>
          </div>
          <div :class="{ 'limit-reached': selectedUserItems.length >= 6 }" class="selection-counter"> Выбрано:
            {{ selectedUserItems.length }}/6
          </div>
        </div>
        <div class="selected-available-item"><h3>Выбранная вещь (справа):</h3>
          <div v-if="selectedAvailableItem" class="selected-item-large"> {{ selectedAvailableItem.name }}</div>
          <div v-else class="empty-placeholder"> Выберите одну вещь из доступных</div>
        </div>
      </div>

      <div class="bottom-section">
        <div class="user-items">
          <h3>Ваши вещи:</h3>
          <div class="items-grid">
            <div
                v-for="item in userItems"
                :key="item.id"
                :class="['item-card', {
          'selected': isUserItemSelected(item),
          'disabled': selectedUserItems.length >= 6 && !isUserItemSelected(item)
        }]"
                @click="toggleUserItem(item)"
            >
              {{ item.name }}
              <div v-if="selectedUserItems.length >= 6 && !isUserItemSelected(item)"
                   class="disabled-overlay">
                Лимит
              </div>
            </div>
          </div>
        </div>

        <div class="available-items">
          <h3>Вещи на выбор:</h3>
          <div class="items-grid">
            <div
                v-for="item in availableItems"
                :key="item.id"
                :class="['item-card', { 'selected': isAvailableItemSelected(item) }]"
                @click="selectAvailableItem(item)"
            >
              {{ item.name }}
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script>
const MAX_SELECTION = 6;

export default {
  name: 'App',

  data() {
    return {
      userItems: [
        {id: 1, name: "Shoes 1"},
        {id: 2, name: "Shoes 2"},
        {id: 3, name: "Shoes 3"},
        {id: 4, name: "Shoes 4"},
        {id: 5, name: "T-shirt 1"},
        {id: 6, name: "T-shirt 2"},
        {id: 7, name: "T-shirt 3"},
        {id: 8, name: "T-shirt 4"}
      ],
      availableItems: [
        {id: 11, name: "Jacket 1"},
        {id: 12, name: "Jacket 2"},
        {id: 13, name: "Jacket 3"},
        {id: 14, name: "Jacket 4"},
        {id: 15, name: "Hoodie 1"},
        {id: 16, name: "Hoodie 2"},
        {id: 17, name: "Hoodie 3"},
        {id: 18, name: "Hoodie 4"}
      ],
      selectedUserItems: [],
      selectedAvailableItem: null
    }
  },

  computed: {
    isSelectionLimitReached() {
      return this.selectedUserItems.length >= MAX_SELECTION;
    }
  },

  methods: {
    toggleUserItem(item) {
      const itemIndex = this.findSelectedUserItemIndex(item.id);

      if (itemIndex > -1) {
        this.selectedUserItems.splice(itemIndex, 1);
      } else if (!this.isSelectionLimitReached) {
        this.selectedUserItems.push(item);
      }
    },

    selectAvailableItem(item) {
      this.selectedAvailableItem = item;
    },

    isUserItemSelected(item) {
      return this.findSelectedUserItemIndex(item.id) > -1;
    },

    isAvailableItemSelected(item) {
      return this.selectedAvailableItem?.id === item.id;
    },

    findSelectedUserItemIndex(itemId) {
      return this.selectedUserItems.findIndex(selected => selected.id === itemId);
    }
  }
}
</script>

<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  #app {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    padding: 20px;
    min-height: 100vh;
  }

  .container {
    max-width: 1400px;
    margin: 0 auto;
  }

  .top-section {
    display: flex;
    gap: 30px;
    margin-bottom: 40px;
  }

  .top-section > div {
    flex: 1;
    padding: 20px;
    border: 2px solid #e2e8f0;
    border-radius: 8px;
  }

  .selected-user-items .selected-list {
    min-height: 260px;
    margin: 15px 0;
  }

  .selected-item {
    padding: 10px 15px;
    margin: 6px 0;
    border-radius: 6px;
    border-left: 4px solid #2196f3;
  }

  .selected-item-large {
    padding: 25px;
    margin: 15px 0;
    border-radius: 10px;
    border-left: 6px solid #2196f3;
    font-size: 20px;
    text-align: center;
  }

  .empty-placeholder {
    padding: 40px 20px;
    text-align: center;
    color: #64748b;
    border-radius: 6px;
    border: 2px dashed #cbd5e1;
  }

  .selection-counter {
    font-weight: bold;
    color: #2196f3;
    margin-top: 15px;
    font-size: 16px;
    padding: 8px 12px;
    border-radius: 6px;
    display: inline-block;
  }

  .selection-counter.limit-reached {
    color: #ef4444;
  }

  .bottom-section {
    display: flex;
    gap: 30px;
  }

  .bottom-section > div {
    flex: 1;
    padding: 25px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
  }

  h3 {
    margin-bottom: 20px;
    padding-bottom: 10px;
    border-bottom: 2px solid #e2e8f0;
  }

  .items-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 15px;
  }

  .item-card {
    padding: 18px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    cursor: pointer;
    text-align: center;
    min-height: 60px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
  }

  .item-card.selected {
    border-color: #4caf50;
    font-weight: bold;
  }

  .item-card.disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .disabled-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.7);
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    border-radius: 8px;
  }
</style>