<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import Chart from 'chart.js/auto';

	// Loan parameters
	let principal = $state(205200);
	let annualRate = $state(5.75);
	let loanTermYears = $state(30);
	let loanStartDate = $state('2026-01');

	// Extra payment options
	let extraMonthly = $state(0);
	let extraYearly = $state(0);
	let extraYearlyMonth = $state(1); // January
	let oneTimePayment = $state(0);
	let oneTimePaymentDate = $state('2026-02');

	// Chart reference
	let chartCanvas: HTMLCanvasElement;
	let chart: Chart | null = null;

	// Slider position for timeline
	let sliderMonth = $state(0);

	// Calculate amortization schedule
	function calculateAmortization(
		principal: number,
		annualRate: number,
		termYears: number,
		extraMonthly: number,
		extraYearly: number,
		extraYearlyMonth: number,
		oneTimePayment: number,
		oneTimePaymentMonth: number
	) {
		const monthlyRate = annualRate / 100 / 12;
		const totalMonths = termYears * 12;

		// Calculate base monthly payment
		const monthlyPayment =
			(principal * (monthlyRate * Math.pow(1 + monthlyRate, totalMonths))) /
			(Math.pow(1 + monthlyRate, totalMonths) - 1);

		const schedule: {
			month: number;
			balance: number;
			principalPaid: number;
			interestPaid: number;
			cumulativePrincipal: number;
			cumulativeInterest: number;
		}[] = [];

		let balance = principal;
		let cumulativePrincipal = 0;
		let cumulativeInterest = 0;

		for (let month = 0; month <= totalMonths && balance > 0; month++) {
			if (month === 0) {
				schedule.push({
					month,
					balance,
					principalPaid: 0,
					interestPaid: 0,
					cumulativePrincipal: 0,
					cumulativeInterest: 0
				});
				continue;
			}

			const interestPayment = balance * monthlyRate;
			let principalPayment = monthlyPayment - interestPayment;

			// Add extra monthly payment
			principalPayment += extraMonthly;

			// Add extra yearly payment
			if ((month - 1) % 12 === extraYearlyMonth - 1) {
				principalPayment += extraYearly;
			}

			// Add one-time payment
			if (month === oneTimePaymentMonth) {
				principalPayment += oneTimePayment;
			}

			// Make sure we don't overpay
			principalPayment = Math.min(principalPayment, balance);
			balance = Math.max(0, balance - principalPayment);

			cumulativePrincipal += principalPayment;
			cumulativeInterest += interestPayment;

			schedule.push({
				month,
				balance,
				principalPaid: principalPayment,
				interestPaid: interestPayment,
				cumulativePrincipal,
				cumulativeInterest
			});

			if (balance <= 0) break;
		}

		return { schedule, monthlyPayment };
	}

	// Parse date to get month offset
	function getMonthOffset(dateStr: string, startDateStr: string): number {
		const [startYear, startMonth] = startDateStr.split('-').map(Number);
		const [year, month] = dateStr.split('-').map(Number);
		return (year - startYear) * 12 + (month - startMonth);
	}

	// Calculate both schedules (with and without extra payments)
	const amortizationData = $derived.by(() => {
		const oneTimeMonth = getMonthOffset(oneTimePaymentDate, loanStartDate);

		const withExtra = calculateAmortization(
			principal,
			annualRate,
			loanTermYears,
			extraMonthly,
			extraYearly,
			extraYearlyMonth,
			oneTimePayment,
			oneTimeMonth
		);

		const withoutExtra = calculateAmortization(
			principal,
			annualRate,
			loanTermYears,
			0,
			0,
			1,
			0,
			0
		);

		return { withExtra, withoutExtra };
	});

	// Summary statistics
	const stats = $derived.by(() => {
		const { withExtra, withoutExtra } = amortizationData;

		const originalTotalInterest =
			withoutExtra.schedule[withoutExtra.schedule.length - 1]?.cumulativeInterest || 0;
		const newTotalInterest =
			withExtra.schedule[withExtra.schedule.length - 1]?.cumulativeInterest || 0;
		const interestSaved = originalTotalInterest - newTotalInterest;

		const originalTermMonths = withoutExtra.schedule.length - 1;
		const newTermMonths = withExtra.schedule.length - 1;
		const monthsSaved = originalTermMonths - newTermMonths;

		return {
			monthlyPayment: withExtra.monthlyPayment,
			totalPrincipal: principal,
			originalTotalInterest,
			newTotalInterest,
			interestSaved,
			originalTermMonths,
			newTermMonths,
			monthsSaved,
			yearsSaved: Math.floor(monthsSaved / 12),
			remainingMonthsSaved: monthsSaved % 12
		};
	});

	// Current month data for slider
	const currentMonthData = $derived.by(() => {
		const { withExtra } = amortizationData;
		const monthIndex = Math.min(sliderMonth, withExtra.schedule.length - 1);
		return withExtra.schedule[monthIndex] || withExtra.schedule[0];
	});

	// Format month to date string
	function monthToDateStr(monthOffset: number): string {
		const [startYear, startMonth] = loanStartDate.split('-').map(Number);
		const totalMonths = (startYear * 12 + startMonth - 1) + monthOffset;
		const year = Math.floor(totalMonths / 12);
		const month = (totalMonths % 12) + 1;
		return `${month.toString().padStart(2, '0')}/${year}`;
	}

	// Format currency
	function formatCurrency(value: number): string {
		return new Intl.NumberFormat('en-US', {
			style: 'currency',
			currency: 'USD',
			minimumFractionDigits: 0,
			maximumFractionDigits: 0
		}).format(value);
	}

	// Format currency compact for mobile
	function formatCurrencyCompact(value: number): string {
		if (value >= 1000000) {
			return '$' + (value / 1000000).toFixed(1) + 'M';
		}
		if (value >= 1000) {
			return '$' + Math.round(value / 1000) + 'K';
		}
		return formatCurrency(value);
	}

	// Format large currency (with K suffix)
	function formatLargeCurrency(value: number): string {
		if (value >= 1000) {
			return '$' + Math.round(value / 1000) + 'K';
		}
		return formatCurrency(value);
	}

	// Update chart
	function updateChart() {
		if (!chartCanvas) return;

		const { withExtra, withoutExtra } = amortizationData;
		const schedule = withExtra.schedule;

		// Sample data points for performance (every 12 months + last)
		const sampleInterval = Math.max(1, Math.floor(schedule.length / 60));
		const sampledIndices: number[] = [];
		for (let i = 0; i < schedule.length; i += sampleInterval) {
			sampledIndices.push(i);
		}
		if (sampledIndices[sampledIndices.length - 1] !== schedule.length - 1) {
			sampledIndices.push(schedule.length - 1);
		}

		const labels = sampledIndices.map((i) => {
			const year = Math.floor(i / 12) + parseInt(loanStartDate.split('-')[0]);
			return year.toString();
		});

		const balanceData = sampledIndices.map((i) => schedule[i]?.balance || 0);
		const principalData = sampledIndices.map((i) => schedule[i]?.cumulativePrincipal || 0);
		const interestData = sampledIndices.map((i) => schedule[i]?.cumulativeInterest || 0);

		// Also calculate original schedule for comparison
		const origSchedule = withoutExtra.schedule;
		const origBalanceData = sampledIndices.map((i) => origSchedule[i]?.balance || 0);

		if (chart) {
			chart.data.labels = labels;
			chart.data.datasets[0].data = balanceData;
			chart.data.datasets[1].data = principalData;
			chart.data.datasets[2].data = interestData;
			if (extraMonthly > 0 || extraYearly > 0 || oneTimePayment > 0) {
				chart.data.datasets[3].data = origBalanceData;
				chart.data.datasets[3].hidden = false;
			} else {
				chart.data.datasets[3].hidden = true;
			}
			chart.update('none');
		} else {
			const ctx = chartCanvas.getContext('2d');
			if (!ctx) return;

			chart = new Chart(ctx, {
				type: 'line',
				data: {
					labels,
					datasets: [
						{
							label: 'Loan Balance',
							data: balanceData,
							borderColor: '#818cf8',
							backgroundColor: 'rgba(129, 140, 248, 0.1)',
							borderWidth: 2,
							fill: true,
							tension: 0.4,
							pointRadius: 0,
							pointHoverRadius: 4
						},
						{
							label: 'Principal Paid',
							data: principalData,
							borderColor: '#0d4f6e',
							backgroundColor: 'transparent',
							borderWidth: 2,
							fill: false,
							tension: 0.4,
							pointRadius: 0,
							pointHoverRadius: 4
						},
						{
							label: 'Interest Paid',
							data: interestData,
							borderColor: '#2dd4bf',
							backgroundColor: 'transparent',
							borderWidth: 2,
							fill: false,
							tension: 0.4,
							pointRadius: 0,
							pointHoverRadius: 4
						},
						{
							label: 'Original Balance',
							data: origBalanceData,
							borderColor: 'rgba(129, 140, 248, 0.3)',
							backgroundColor: 'transparent',
							borderWidth: 2,
							borderDash: [5, 5],
							fill: false,
							tension: 0.4,
							pointRadius: 0,
							hidden: true
						}
					]
				},
				options: {
					responsive: true,
					maintainAspectRatio: false,
					interaction: {
						intersect: false,
						mode: 'index'
					},
					plugins: {
						legend: {
							display: false
						},
						tooltip: {
							backgroundColor: 'rgba(15, 23, 42, 0.9)',
							titleColor: '#f8fafc',
							bodyColor: '#cbd5e1',
							borderColor: 'rgba(148, 163, 184, 0.2)',
							borderWidth: 1,
							padding: 8,
							displayColors: true,
							titleFont: {
								size: 12
							},
							bodyFont: {
								size: 11
							},
							callbacks: {
								label: function (context) {
									return `${context.dataset.label}: ${formatCurrency(context.parsed.y)}`;
								}
							}
						}
					},
					scales: {
						x: {
							grid: {
								color: 'rgba(148, 163, 184, 0.1)'
							},
							ticks: {
								color: '#64748b',
								font: {
									family: 'DM Sans',
									size: 10
								},
								maxRotation: 0,
								autoSkip: true,
								maxTicksLimit: 6
							}
						},
						y: {
							grid: {
								color: 'rgba(148, 163, 184, 0.1)'
							},
							ticks: {
								color: '#64748b',
								font: {
									family: 'DM Sans',
									size: 10
								},
								callback: function (value) {
									return formatLargeCurrency(value as number);
								},
								maxTicksLimit: 5
							}
						}
					}
				}
			});
		}
	}

	// React to data changes
	$effect(() => {
		// Access all reactive dependencies
		amortizationData;
		updateChart();
	});

	onMount(() => {
		updateChart();
	});

	onDestroy(() => {
		if (chart) {
			chart.destroy();
		}
	});

	// Handle slider interaction
	function handleSliderInput(e: Event) {
		const target = e.target as HTMLInputElement;
		sliderMonth = parseInt(target.value);
	}
</script>

<svelte:head>
	<title>Loan Amortization Calculator</title>
	<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
</svelte:head>

<div class="min-h-screen bg-slate-950 relative overflow-x-hidden">
	<!-- Background effects - hidden on mobile for performance -->
	<div class="absolute inset-0 pointer-events-none hidden sm:block">
		<div
			class="absolute top-0 left-1/4 w-96 h-96 bg-amber-500/5 rounded-full blur-3xl"
		></div>
		<div
			class="absolute bottom-1/4 right-1/4 w-[500px] h-[500px] bg-indigo-500/5 rounded-full blur-3xl"
		></div>
	</div>

	<div class="relative z-10 w-full px-4 sm:px-6 lg:px-8 py-4 sm:py-8 mx-auto max-w-7xl box-border">
		<!-- Header -->
		<header class="mb-6 sm:mb-12">
			<h1 class="text-2xl sm:text-4xl md:text-5xl font-display text-white mb-1 sm:mb-2">
				Loan Amortization
			</h1>
			<p class="text-slate-400 text-sm sm:text-lg">
				Visualize how extra payments accelerate your path to freedom
			</p>
		</header>

		<!-- Mobile: Stats at top -->
		<div class="lg:hidden mb-4 w-full overflow-hidden">
			<div class="grid grid-cols-2 gap-2 sm:gap-3 w-full">
				<div class="glass-card p-3 sm:p-4">
					<p class="text-lg sm:text-xl font-semibold text-indigo-400 font-mono">
						{formatCurrencyCompact(stats.newTotalInterest)}
					</p>
					<p class="text-xs text-slate-400 uppercase tracking-wider">Total Interest</p>
				</div>
				<div class="glass-card p-3 sm:p-4">
					<p class="text-lg sm:text-xl font-semibold text-emerald-400 font-mono">
						{formatCurrencyCompact(stats.interestSaved)}
					</p>
					<p class="text-xs text-slate-400 uppercase tracking-wider">Interest Saved</p>
				</div>
				<div class="glass-card p-3 sm:p-4">
					<p class="text-lg sm:text-xl font-semibold text-cyan-400 font-mono">
						{Math.floor(stats.newTermMonths / 12)}y {stats.newTermMonths % 12}m
					</p>
					<p class="text-xs text-slate-400 uppercase tracking-wider">New Term</p>
				</div>
				<div class="glass-card p-3 sm:p-4">
					<p class="text-lg sm:text-xl font-semibold text-amber-400 font-mono">
						{stats.yearsSaved}y {stats.remainingMonthsSaved}m
					</p>
					<p class="text-xs text-slate-400 uppercase tracking-wider">Time Saved</p>
				</div>
			</div>
		</div>

		<div class="grid lg:grid-cols-[380px_1fr] xl:grid-cols-[400px_1fr] gap-4 sm:gap-6 lg:gap-8 w-full overflow-hidden">
			<!-- Left Column - Inputs -->
			<div class="space-y-4 sm:space-y-6 order-2 lg:order-1 w-full max-w-full overflow-hidden">
				<!-- Loan Details Card -->
				<div class="glass-card p-4 sm:p-6">
					<h2 class="text-lg sm:text-xl font-display text-white mb-4 sm:mb-6">Loan Details</h2>

					<div class="space-y-4 sm:space-y-5">
						<div class="grid grid-cols-1 min-[480px]:grid-cols-2 gap-3 sm:gap-4">
							<div>
								<label for="principal" class="input-label text-xs sm:text-sm">Loan Amount</label>
								<div class="relative">
									<span class="absolute left-3 sm:left-4 top-1/2 -translate-y-1/2 text-slate-500 text-sm"
										>$</span
									>
									<input
										id="principal"
										type="number"
										bind:value={principal}
										class="input-field pl-7 sm:pl-8 text-base sm:text-lg"
										min="0"
										step="1000"
									/>
								</div>
							</div>

							<div>
								<label for="rate" class="input-label text-xs sm:text-sm">Interest Rate</label>
								<div class="relative">
									<input
										id="rate"
										type="number"
										bind:value={annualRate}
										class="input-field pr-8 text-base sm:text-lg"
										min="0"
										max="30"
										step="0.125"
									/>
									<span class="absolute right-3 sm:right-4 top-1/2 -translate-y-1/2 text-slate-500 text-sm"
										>%</span
									>
								</div>
							</div>
						</div>

						<div class="grid grid-cols-1 min-[480px]:grid-cols-2 gap-3 sm:gap-4">
							<div>
								<label for="term" class="input-label text-xs sm:text-sm">Term (Years)</label>
								<input
									id="term"
									type="number"
									bind:value={loanTermYears}
									class="input-field text-base sm:text-lg"
									min="1"
									max="50"
								/>
							</div>

							<div>
								<label for="startDate" class="input-label text-xs sm:text-sm">Start Date</label>
								<input
									id="startDate"
									type="month"
									bind:value={loanStartDate}
									class="input-field text-base sm:text-lg"
								/>
							</div>
						</div>
					</div>
				</div>

				<!-- Extra Payments Card -->
				<div class="glass-card p-4 sm:p-6">
					<h2 class="text-lg sm:text-xl font-display text-white mb-1 sm:mb-2">Extra Payments</h2>
					<p class="text-xs sm:text-sm text-slate-500 mb-4 sm:mb-6">
						Applied directly to principal
					</p>

					<div class="space-y-4 sm:space-y-5">
						<div>
							<label for="extraMonthly" class="input-label text-xs sm:text-sm">Extra Monthly</label>
							<div class="relative">
								<span class="absolute left-3 sm:left-4 top-1/2 -translate-y-1/2 text-slate-500 text-sm"
									>$</span
								>
								<input
									id="extraMonthly"
									type="number"
									bind:value={extraMonthly}
									class="input-field pl-7 sm:pl-8 text-base sm:text-lg"
									min="0"
									step="50"
								/>
							</div>
						</div>

						<div class="grid grid-cols-1 min-[480px]:grid-cols-2 gap-3 sm:gap-4">
							<div>
								<label for="extraYearly" class="input-label text-xs sm:text-sm">Extra Yearly</label>
								<div class="relative">
									<span
										class="absolute left-3 sm:left-4 top-1/2 -translate-y-1/2 text-slate-500 text-sm"
										>$</span
									>
									<input
										id="extraYearly"
										type="number"
										bind:value={extraYearly}
										class="input-field pl-7 sm:pl-8 text-base sm:text-lg"
										min="0"
										step="500"
									/>
								</div>
							</div>
							<div>
								<label for="extraYearlyMonth" class="input-label text-xs sm:text-sm">In Month</label>
								<select id="extraYearlyMonth" bind:value={extraYearlyMonth} class="input-field text-base sm:text-lg">
									<option value={1}>Jan</option>
									<option value={2}>Feb</option>
									<option value={3}>Mar</option>
									<option value={4}>Apr</option>
									<option value={5}>May</option>
									<option value={6}>Jun</option>
									<option value={7}>Jul</option>
									<option value={8}>Aug</option>
									<option value={9}>Sep</option>
									<option value={10}>Oct</option>
									<option value={11}>Nov</option>
									<option value={12}>Dec</option>
								</select>
							</div>
						</div>

						<div class="grid grid-cols-1 min-[480px]:grid-cols-2 gap-3 sm:gap-4">
							<div>
								<label for="oneTime" class="input-label text-xs sm:text-sm">One-Time</label>
								<div class="relative">
									<span
										class="absolute left-3 sm:left-4 top-1/2 -translate-y-1/2 text-slate-500 text-sm"
										>$</span
									>
									<input
										id="oneTime"
										type="number"
										bind:value={oneTimePayment}
										class="input-field pl-7 sm:pl-8 text-base sm:text-lg"
										min="0"
										step="1000"
									/>
								</div>
							</div>
							<div>
								<label for="oneTimeDate" class="input-label text-xs sm:text-sm">Date</label>
								<input
									id="oneTimeDate"
									type="month"
									bind:value={oneTimePaymentDate}
									class="input-field text-base sm:text-lg"
								/>
							</div>
						</div>
					</div>
				</div>

				<!-- Monthly Payment -->
				<div class="glass-card p-4 sm:p-6 border-l-4 border-l-amber-500">
					<div class="flex items-baseline justify-between">
						<div>
							<p class="text-xs sm:text-sm text-slate-400 uppercase tracking-wider">
								Monthly Payment
							</p>
							<p class="text-2xl sm:text-3xl font-mono font-semibold text-white mt-1">
								{formatCurrency(stats.monthlyPayment)}
							</p>
						</div>
						{#if extraMonthly > 0}
							<div class="text-right">
								<p class="text-xs text-slate-500">+ extra</p>
								<p class="text-base sm:text-lg font-mono text-amber-400">
									{formatCurrency(extraMonthly)}
								</p>
							</div>
						{/if}
					</div>
				</div>
			</div>

			<!-- Right Column - Chart & Stats -->
			<div class="space-y-4 sm:space-y-6 order-1 lg:order-2 w-full max-w-full overflow-hidden">
				<!-- Desktop Stats Row - Hidden on mobile -->
				<div class="hidden lg:grid grid-cols-4 gap-4">
					<div class="glass-card p-5">
						<p class="stat-value text-indigo-400">
							{formatCurrency(stats.newTotalInterest)}
						</p>
						<p class="stat-label">Total Interest</p>
					</div>
					<div class="glass-card p-5">
						<p class="stat-value text-emerald-400">
							{formatCurrency(stats.interestSaved)}
						</p>
						<p class="stat-label">Interest Saved</p>
					</div>
					<div class="glass-card p-5">
						<p class="stat-value text-cyan-400">
							{Math.floor(stats.newTermMonths / 12)}y {stats.newTermMonths % 12}m
						</p>
						<p class="stat-label">New Term</p>
					</div>
					<div class="glass-card p-5">
						<p class="stat-value text-amber-400">
							{stats.yearsSaved}y {stats.remainingMonthsSaved}m
						</p>
						<p class="stat-label">Time Saved</p>
					</div>
				</div>

				<!-- Chart Card -->
				<div class="glass-card p-3 sm:p-6 w-full max-w-full">
					<!-- Tab-like header - simplified on mobile -->
					<div class="flex gap-4 sm:gap-8 mb-4 sm:mb-6 border-b border-slate-700/50 pb-3 sm:pb-4">
						<button class="text-slate-400 hover:text-white transition-colors text-sm sm:text-base">
							Monthly
						</button>
						<button
							class="text-white border-b-2 border-amber-500 pb-3 sm:pb-4 -mb-3 sm:-mb-4 font-medium text-sm sm:text-base"
						>
							Amortization
						</button>
					</div>

					<!-- Chart - constrained on mobile portrait -->
					<div class="h-[200px] min-[480px]:h-[250px] sm:h-[350px] lg:h-[400px] relative w-full max-w-full">
						<canvas bind:this={chartCanvas} class="max-w-full"></canvas>
					</div>

					<!-- Timeline Slider -->
					<div class="mt-4 sm:mt-6 pt-4 sm:pt-6 border-t border-slate-700/50">
						<div class="flex items-center gap-2 sm:gap-4">
							<input
								type="range"
								min="0"
								max={amortizationData.withExtra.schedule.length - 1}
								value={sliderMonth}
								oninput={handleSliderInput}
								class="flex-1 h-2 bg-slate-800 rounded-full appearance-none cursor-pointer
									   [&::-webkit-slider-thumb]:appearance-none
									   [&::-webkit-slider-thumb]:w-5
									   [&::-webkit-slider-thumb]:h-5
									   [&::-webkit-slider-thumb]:rounded-full
									   [&::-webkit-slider-thumb]:bg-amber-500
									   [&::-webkit-slider-thumb]:shadow-lg
									   [&::-webkit-slider-thumb]:cursor-grab
									   [&::-moz-range-thumb]:w-5
									   [&::-moz-range-thumb]:h-5
									   [&::-moz-range-thumb]:rounded-full
									   [&::-moz-range-thumb]:bg-amber-500
									   [&::-moz-range-thumb]:border-0"
							/>
							<span
								class="bg-slate-800 px-2 sm:px-3 py-1 sm:py-1.5 rounded-lg text-xs sm:text-sm font-mono text-slate-300 min-w-[70px] sm:min-w-[100px] text-center"
							>
								{monthToDateStr(sliderMonth)}
							</span>
						</div>
					</div>

					<!-- Legend & Current Values - Responsive grid -->
					<div class="mt-4 sm:mt-6 grid grid-cols-1 min-[400px]:grid-cols-3 gap-2 sm:gap-4">
						<div class="flex items-center gap-2 sm:gap-3">
							<span class="w-3 h-3 sm:w-4 sm:h-4 rounded-full bg-[#0d4f6e] flex-shrink-0"></span>
							<div class="min-w-0 flex-1 flex min-[400px]:flex-col items-center min-[400px]:items-start gap-1 min-[400px]:gap-0">
								<p class="text-xs text-slate-400">Principal</p>
								<p class="font-mono text-sm sm:text-lg text-white truncate">
									{formatCurrencyCompact(currentMonthData.cumulativePrincipal)}
								</p>
							</div>
						</div>
						<div class="flex items-center gap-2 sm:gap-3">
							<span class="w-3 h-3 sm:w-4 sm:h-4 rounded-full bg-[#2dd4bf] flex-shrink-0"></span>
							<div class="min-w-0 flex-1 flex min-[400px]:flex-col items-center min-[400px]:items-start gap-1 min-[400px]:gap-0">
								<p class="text-xs text-slate-400">Interest</p>
								<p class="font-mono text-sm sm:text-lg text-white truncate">
									{formatCurrencyCompact(currentMonthData.cumulativeInterest)}
								</p>
							</div>
						</div>
						<div class="flex items-center gap-2 sm:gap-3">
							<span class="w-3 h-3 sm:w-4 sm:h-4 rounded-full bg-[#818cf8] flex-shrink-0"></span>
							<div class="min-w-0 flex-1 flex min-[400px]:flex-col items-center min-[400px]:items-start gap-1 min-[400px]:gap-0">
								<p class="text-xs text-slate-400">Balance</p>
								<p class="font-mono text-sm sm:text-lg text-white truncate">
									{formatCurrencyCompact(currentMonthData.balance)}
								</p>
							</div>
						</div>
					</div>
				</div>

				<!-- Comparison info -->
				{#if stats.interestSaved > 0}
					<div
						class="glass-card p-4 sm:p-6 border border-emerald-500/30 bg-emerald-500/5"
					>
						<div class="flex items-start gap-3 sm:gap-4">
							<div
								class="w-10 h-10 sm:w-12 sm:h-12 rounded-xl bg-emerald-500/20 flex items-center justify-center flex-shrink-0"
							>
								<svg
									class="w-5 h-5 sm:w-6 sm:h-6 text-emerald-400"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
								>
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"
									/>
								</svg>
							</div>
							<div>
								<h3 class="text-base sm:text-lg font-display text-white mb-1">
									Extra Payments Impact
								</h3>
								<p class="text-sm sm:text-base text-slate-400">
									Save
									<span class="text-emerald-400 font-semibold">
										{formatCurrencyCompact(stats.interestSaved)}
									</span>
									in interest and pay off
									<span class="text-emerald-400 font-semibold">
										{stats.yearsSaved > 0 ? `${stats.yearsSaved}y` : ''}
										{stats.remainingMonthsSaved > 0
											? `${stats.yearsSaved > 0 ? ' ' : ''}${stats.remainingMonthsSaved}m`
											: ''}
									</span>
									early.
								</p>
							</div>
						</div>
					</div>
				{/if}
			</div>
		</div>
	</div>
</div>
