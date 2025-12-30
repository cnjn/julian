<script lang="ts">
  import Icon from '@iconify/svelte';

  interface Props {
    startDate?: Date;
    endDate?: Date;
    onDateChange?: (startDate: Date | null, endDate: Date | null) => void;
  }

  let { startDate = new Date(), endDate = new Date(), onDateChange }: Props = $props();

  let isOpen = $state(false);
  let currentMonth1 = $state(new Date(startDate));
  let currentMonth2 = $state(new Date(startDate.getFullYear(), startDate.getMonth() + 1, 1));
  let selectingStart = $state(true);
  let tempStartDate = $state<Date | null>(startDate);
  let tempEndDate = $state<Date | null>(endDate);
  let hoverDate = $state<Date | null>(null);

  const quickOptions = [
    { label: '今天', days: 0 },
    { label: '昨天', days: -1 },
    { label: '最近7天', days: -7 },
    { label: '最近30天', days: -30 },
    { label: '本月', days: 'thisMonth' },
    { label: '上月', days: 'lastMonth' }
  ];

  function formatDate(date: Date | null): string {
    if (!date) return '';
    return `${date.getFullYear()}/${String(date.getMonth() + 1).padStart(2, '0')}/${String(date.getDate()).padStart(2, '0')}`;
  }

  function formatDateWithSlashes(date: Date | null): string {
    if (!date) return '';
    return `${date.getFullYear()} / ${String(date.getMonth() + 1).padStart(2, '0')} / ${String(date.getDate()).padStart(2, '0')}`;
  }

  function getMonthDays(year: number, month: number): Date[] {
    const firstDay = new Date(year, month, 1);
    const lastDay = new Date(year, month + 1, 0);
    const days: Date[] = [];

    // Get day of week (0 = Sunday, 1 = Monday, etc.)
    const firstDayOfWeek = firstDay.getDay();
    const offset = firstDayOfWeek === 0 ? 6 : firstDayOfWeek - 1;

    // Add previous month days
    for (let i = offset - 1; i >= 0; i--) {
      days.push(new Date(year, month, -i));
    }

    // Add current month days
    for (let i = 1; i <= lastDay.getDate(); i++) {
      days.push(new Date(year, month, i));
    }

    // Add next month days to fill the grid
    const remainingDays = 42 - days.length;
    for (let i = 1; i <= remainingDays; i++) {
      days.push(new Date(year, month + 1, i));
    }

    return days;
  }

  function isSameDay(date1: Date | null, date2: Date | null): boolean {
    if (!date1 || !date2) return false;
    return date1.getFullYear() === date2.getFullYear() &&
           date1.getMonth() === date2.getMonth() &&
           date1.getDate() === date2.getDate();
  }

  function isInRange(date: Date): boolean {
    if (!tempStartDate || !tempEndDate) return false;
    return date >= tempStartDate && date <= tempEndDate;
  }

  function isInHoverRange(date: Date): boolean {
    if (!tempStartDate || !hoverDate || tempEndDate) return false;
    const start = tempStartDate < hoverDate ? tempStartDate : hoverDate;
    const end = tempStartDate < hoverDate ? hoverDate : tempStartDate;
    return date >= start && date <= end;
  }

  function isCurrentMonth(date: Date, monthDate: Date): boolean {
    return date.getMonth() === monthDate.getMonth();
  }

  function selectDate(date: Date) {
    if (selectingStart) {
      tempStartDate = date;
      tempEndDate = null;
      hoverDate = null;
      selectingStart = false;
    } else {
      if (date < tempStartDate!) {
        tempEndDate = tempStartDate;
        tempStartDate = date;
      } else {
        tempEndDate = date;
      }
      hoverDate = null;
      selectingStart = true;
    }
  }

  function handleMouseEnter(date: Date) {
    if (!selectingStart && tempStartDate && !tempEndDate) {
      hoverDate = date;
    }
  }

  function handleMouseLeave() {
    if (!selectingStart && tempStartDate && !tempEndDate) {
      hoverDate = null;
    }
  }

  function previousMonth(monthNumber: 1 | 2) {
    if (monthNumber === 1) {
      currentMonth1 = new Date(currentMonth1.getFullYear(), currentMonth1.getMonth() - 1, 1);
      currentMonth2 = new Date(currentMonth1.getFullYear(), currentMonth1.getMonth() + 1, 1);
    }
  }

  function nextMonth(monthNumber: 1 | 2) {
    if (monthNumber === 2) {
      currentMonth2 = new Date(currentMonth2.getFullYear(), currentMonth2.getMonth() + 1, 1);
      currentMonth1 = new Date(currentMonth2.getFullYear(), currentMonth2.getMonth() - 1, 1);
    }
  }

  function selectQuickOption(option: typeof quickOptions[0]) {
    const today = new Date();
    today.setHours(0, 0, 0, 0);

    if (typeof option.days === 'number') {
      if (option.days === 0) {
        tempStartDate = new Date(today);
        tempEndDate = new Date(today);
      } else if (option.days === -1) {
        const yesterday = new Date(today);
        yesterday.setDate(yesterday.getDate() - 1);
        tempStartDate = new Date(yesterday);
        tempEndDate = new Date(yesterday);
      } else {
        const startDate = new Date(today);
        startDate.setDate(startDate.getDate() + option.days);
        tempStartDate = new Date(startDate);
        tempEndDate = new Date(today);
      }
    } else if (option.days === 'thisMonth') {
      tempStartDate = new Date(today.getFullYear(), today.getMonth(), 1);
      tempEndDate = new Date(today);
    } else if (option.days === 'lastMonth') {
      tempStartDate = new Date(today.getFullYear(), today.getMonth() - 1, 1);
      tempEndDate = new Date(today.getFullYear(), today.getMonth(), 0);
    }

    currentMonth1 = new Date(tempStartDate!);
    currentMonth2 = new Date(tempStartDate!.getFullYear(), tempStartDate!.getMonth() + 1, 1);
  }

  function togglePicker() {
    isOpen = !isOpen;
    if (isOpen) {
      tempStartDate = startDate;
      tempEndDate = endDate;
      hoverDate = null;
      selectingStart = true;
      currentMonth1 = new Date(startDate);
      currentMonth2 = new Date(startDate.getFullYear(), startDate.getMonth() + 1, 1);
    } else {
      onDateChange?.(tempStartDate, tempEndDate);
    }
  }

  function parseDate(dateStr: string): Date | null {
    const parts = dateStr.trim().split(/\s*\/\s*/);
    if (parts.length !== 3) return null;

    const year = parseInt(parts[0]);
    const month = parseInt(parts[1]) - 1;
    const day = parseInt(parts[2]);

    if (isNaN(year) || isNaN(month) || isNaN(day)) return null;
    if (month < 0 || month > 11) return null;
    if (day < 1 || day > 31) return null;

    const date = new Date(year, month, day);
    if (date.getFullYear() !== year || date.getMonth() !== month || date.getDate() !== day) {
      return null;
    }

    return date;
  }

  function handleStartDateInput(event: Event) {
    const input = event.target as HTMLInputElement;
    const date = parseDate(input.value);
    if (date) {
      tempStartDate = date;
      if (tempEndDate && date > tempEndDate) {
        const temp = tempEndDate;
        tempEndDate = date;
        tempStartDate = temp;
      }
      currentMonth1 = new Date(tempStartDate);
      currentMonth2 = new Date(tempStartDate.getFullYear(), tempStartDate.getMonth() + 1, 1);
    }
  }

  function handleEndDateInput(event: Event) {
    const input = event.target as HTMLInputElement;
    const date = parseDate(input.value);
    if (date) {
      tempEndDate = date;
      if (tempStartDate && date < tempStartDate) {
        const temp = tempStartDate;
        tempStartDate = date;
        tempEndDate = temp;
      }
      currentMonth1 = new Date(tempStartDate!);
      currentMonth2 = new Date(tempStartDate!.getFullYear(), tempStartDate!.getMonth() + 1, 1);
    }
  }
</script>

<div class="relative inline-block w-full max-w-md">
  <!-- Input -->
  <button
    onclick={togglePicker}
    class="w-full px-4 py-3 bg-background border border-input rounded-lg flex items-center justify-between hover:border-ring focus:outline-none focus:ring-2 focus:ring-ring transition-all"
  >
    <span class="text-foreground">
      {formatDate(tempStartDate)} – {formatDate(tempEndDate)}
    </span>
    <Icon icon="mdi:calendar" class="text-xl text-muted-foreground" />
  </button>

  <!-- Dropdown -->
  {#if isOpen}
    <div class="absolute z-50 mt-2 bg-popover border border-border rounded-lg shadow-lg overflow-hidden">
      <div class="flex">
        <!-- Quick Options -->
        <div class="w-40 bg-muted/30 p-4 border-r border-border">
          {#each quickOptions as option (option.label)}
            <button
              onclick={() => selectQuickOption(option)}
              class="w-full text-left px-3 py-2 text-sm text-foreground hover:bg-accent hover:text-accent-foreground rounded-md transition-colors"
            >
              {option.label}
            </button>
          {/each}
        </div>

        <!-- Calendar -->
        <div class="flex gap-4 p-6">
          <!-- Month 1 -->
          <div class="w-80">
            <div class="flex items-center justify-between mb-4">
              <button
                onclick={() => previousMonth(1)}
                class="p-1 hover:bg-accent rounded transition-colors"
              >
                <Icon icon="mdi:chevron-left" class="text-xl" />
              </button>
              <h3 class="text-lg font-semibold">
                {currentMonth1.getFullYear()}年{currentMonth1.getMonth() + 1}月
              </h3>
              <div class="w-6"></div>
            </div>

            <!-- Week headers -->
            <div class="grid grid-cols-7 gap-1 mb-2">
              {#each ['一', '二', '三', '四', '五', '六', '日'] as day (day)}
                <div class="text-center text-sm text-muted-foreground py-2">{day}</div>
              {/each}
            </div>

            <!-- Days -->
            <div class="grid grid-cols-7 gap-1">
              {#each getMonthDays(currentMonth1.getFullYear(), currentMonth1.getMonth()) as day (day.getTime())}
                <button
                  onclick={() => selectDate(day)}
                  onmouseenter={() => handleMouseEnter(day)}
                  onmouseleave={handleMouseLeave}
                  class="aspect-square flex items-center justify-center text-sm rounded-full transition-colors
                    {!isCurrentMonth(day, currentMonth1) ? 'text-muted-foreground/40' : ''}
                    {isSameDay(day, tempStartDate) || isSameDay(day, tempEndDate) ? 'bg-orange-500 text-white font-semibold' : ''}
                    {isInRange(day) && !isSameDay(day, tempStartDate) && !isSameDay(day, tempEndDate) ? 'bg-orange-100' : ''}
                    {isInHoverRange(day) && !isSameDay(day, tempStartDate) && !isSameDay(day, hoverDate) ? 'bg-orange-50' : ''}
                    {isSameDay(day, hoverDate) && !selectingStart ? 'bg-orange-300 text-white' : ''}
                    {!isSameDay(day, tempStartDate) && !isSameDay(day, tempEndDate) && !isInRange(day) && !isInHoverRange(day) ? 'hover:bg-accent' : ''}"
                >
                  {day.getDate()}
                </button>
              {/each}
            </div>
          </div>

          <!-- Month 2 -->
          <div class="w-80">
            <div class="flex items-center justify-between mb-4">
              <div class="w-6"></div>
              <h3 class="text-lg font-semibold">
                {currentMonth2.getFullYear()}年{currentMonth2.getMonth() + 1}月
              </h3>
              <button
                onclick={() => nextMonth(2)}
                class="p-1 hover:bg-accent rounded transition-colors"
              >
                <Icon icon="mdi:chevron-right" class="text-xl" />
              </button>
            </div>

            <!-- Week headers -->
            <div class="grid grid-cols-7 gap-1 mb-2">
              {#each ['一', '二', '三', '四', '五', '六', '日'] as day (day)}
                <div class="text-center text-sm text-muted-foreground py-2">{day}</div>
              {/each}
            </div>

            <!-- Days -->
            <div class="grid grid-cols-7 gap-1">
              {#each getMonthDays(currentMonth2.getFullYear(), currentMonth2.getMonth()) as day (day.getTime())}
                <button
                  onclick={() => selectDate(day)}
                  onmouseenter={() => handleMouseEnter(day)}
                  onmouseleave={handleMouseLeave}
                  class="aspect-square flex items-center justify-center text-sm rounded-full transition-colors
                    {!isCurrentMonth(day, currentMonth2) ? 'text-muted-foreground/40' : ''}
                    {isSameDay(day, tempStartDate) || isSameDay(day, tempEndDate) ? 'bg-orange-500 text-white font-semibold' : ''}
                    {isInRange(day) && !isSameDay(day, tempStartDate) && !isSameDay(day, tempEndDate) ? 'bg-orange-100' : ''}
                    {isInHoverRange(day) && !isSameDay(day, tempStartDate) && !isSameDay(day, hoverDate) ? 'bg-orange-50' : ''}
                    {isSameDay(day, hoverDate) && !selectingStart ? 'bg-orange-300 text-white' : ''}
                    {!isSameDay(day, tempStartDate) && !isSameDay(day, tempEndDate) && !isInRange(day) && !isInHoverRange(day) ? 'hover:bg-accent' : ''}"
                >
                  {day.getDate()}
                </button>
              {/each}
            </div>
          </div>
        </div>
      </div>

      <!-- Footer -->
      <div class="border-t border-border p-4 flex items-center justify-center gap-4">
        <input
          type="text"
          value={formatDateWithSlashes(tempStartDate)}
          oninput={handleStartDateInput}
          placeholder="年 / 月 / 日"
          class="w-48 px-4 py-2 text-lg text-center bg-background border border-input rounded-lg focus:outline-none focus:ring-2 focus:ring-ring transition-all"
        />
        <span class="text-muted-foreground text-lg">–</span>
        <input
          type="text"
          value={formatDateWithSlashes(tempEndDate || hoverDate)}
          oninput={handleEndDateInput}
          placeholder="年 / 月 / 日"
          class="w-48 px-4 py-2 text-lg text-center bg-background border border-input rounded-lg focus:outline-none focus:ring-2 focus:ring-ring transition-all"
        />
      </div>
    </div>
  {/if}
</div>
