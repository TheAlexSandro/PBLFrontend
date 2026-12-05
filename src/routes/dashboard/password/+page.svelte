<script lang="ts">
	import Navbar from '#lib/components/navbar.svelte';
	import Footer from '#lib/components/footer.svelte';
	import Load from '#lib/components/load.svelte';
	import { onMount } from 'svelte';
	import { isLoggedIn } from '#lib/utils/utils.ts';
	import { proxyPost, ApiError } from '#lib/utils/api.ts';

	let windowLoading = $state(true);
	let showPassword = $state(false);
	let usn = $state('');
	let pwd = $state('');
	let inputError = $state('');
	let success = $state('');
	let isLoading = $state(false);

	onMount(async () => {
		const log = await isLoggedIn(true);
		if (!log) return;

		windowLoading = false;
	});

	const save = async (e: Event) => {
		e.preventDefault();
		if (isLoading) return;

		isLoading = true;
		inputError = '';
		success = '';

		const username = usn.trim();
		const password = pwd;

		try {
			await proxyPost({ path: 'admin', ep: 'changePassword' }, { username, password });
			success = `Sandi untuk "${username}" berhasil diganti.`;
			usn = '';
			pwd = '';
			showPassword = false;
		} catch (err) {
			if (err instanceof ApiError && err.status === 403) {
				inputError = 'Anda tidak diizinkan untuk melakukan ini';
			} else if (err instanceof ApiError && err.status === 404) {
				inputError = 'User tidak ditemukan';
			} else {
				inputError = err instanceof Error ? err.message : 'Something went wrong...';
			}
		} finally {
			isLoading = false;
		}
	};
</script>

<svelte:head>
	<title>Ganti Sandi - PBL Dashboard</title>
	<meta name="description" content="Ganti Sandi - SMKN 1 Blitar" />
</svelte:head>

{#if windowLoading}
	<Load />
{:else}
	<Navbar />

	<main class="wrap">
		<a class="back" href="/dashboard"><i class="ri-arrow-left-line"></i> Dashboard</a>

		<form class="auth" method="post" onsubmit={save}>
			<div class="top">
				<h1>Ganti Sandi</h1>
				<p>Masukkan username dan sandi baru pada form di bawah</p>
			</div>

			<label for="username">Username</label>
			<div class="field">
				<input
					disabled={isLoading}
					type="text"
					id="username"
					name="username"
					placeholder="username..."
					autocomplete="off"
					autocapitalize="off"
					spellcheck="false"
					maxlength="100"
					bind:value={usn}
					required
				/>
			</div>

			<label for="sandi">Sandi Baru</label>
			<div class="field">
				<input
					disabled={isLoading}
					id="sandi"
					name="sandi"
					type={showPassword ? 'text' : 'password'}
					placeholder="••••••••"
					autocomplete="new-password"
					maxlength="200"
					bind:value={pwd}
					required
				/>

				{#if pwd}
					<button
						disabled={isLoading}
						type="button"
						aria-label="Hapus sandi"
						onclick={() => (pwd = '')}
					>
						<i class="ri-close-circle-line"></i>
					</button>
				{/if}
			</div>

			{#if inputError}<div class="error" role="alert">{inputError}</div>{/if}
			{#if success}<div class="success" role="status">{success}</div>{/if}

			<label class="show">
				<input type="checkbox" bind:checked={showPassword} />
				Tampilkan kata sandi
			</label>

			<button disabled={isLoading} class="btn" type="submit">
				{!isLoading ? 'Simpan' : 'Memproses...'}
			</button>
		</form>
	</main>

	<Footer />
{/if}

<style>
	.wrap {
		display: flex;
		flex-direction: column;
		gap: 20px;
		width: min(100% - 32px, 960px);
		margin: 20px auto 48px;
		min-height: 95dvh;
	}

	.back {
		align-self: flex-start;
		display: inline-flex;
		align-items: center;
		gap: 6px;
		font-size: 0.9rem;
	}

	.auth {
		display: flex;
		flex-direction: column;
		gap: 8px;
		align-self: flex-start;
		width: min(100%, 420px);
		margin-top: 4px;
		padding: 28px 24px;
		background: var(--color-surface);
		border: 1px solid var(--color-border);
		border-radius: 20px;
		color: var(--color-on-dark);
	}

	.auth .top {
		margin-bottom: 16px;
		text-align: left;
	}

	.auth .error,
	.auth .success {
		text-align: left;
		font-size: 13px;
		margin: -2px 0;
	}

	.auth .top h1 {
		margin-bottom: 8px;
		font-size: 1.75rem;
		font-weight: 700;
	}

	.auth .top p {
		font-size: 0.95rem;
		line-height: 1.5;
		color: var(--color-neutral);
	}

	.auth label {
		font-size: 0.9rem;
		font-weight: 600;
	}

	.auth .field {
		position: relative;
		width: 100%;
		height: 52px;
		background: var(--color-bg);
		border: 1px solid var(--color-border);
		border-radius: 14px;
		transition:
			border-color 0.2s ease,
			box-shadow 0.2s ease;
	}

	.auth .field:focus-within {
		border-color: var(--color-primary);
		box-shadow: 0 0 0 3px var(--color-primary-border);
	}

	.auth .field input:disabled {
		color: var(--color-neutral);
		opacity: 0.7;
	}

	.auth .field input {
		background: none;
		width: 100%;
		height: 100%;
		padding: 0 16px;
		border-radius: 14px;
		border: 0;
		outline: 0;
		color: var(--color-on-dark);
	}

	.auth .field input::placeholder {
		color: var(--color-neutral);
		opacity: 0.7;
	}

	.auth .field button {
		position: absolute;
		top: 0;
		right: 0;
		display: grid;
		place-items: center;
		height: 100%;
		padding: 0 14px;
		border: 0;
		color: var(--color-neutral);
		background: var(--color-bg);
		border-top-right-radius: 14px;
		border-bottom-right-radius: 14px;
		font-size: 1.2rem;
		cursor: pointer;
		transition: color 0.15s ease;
	}

	.auth .field button:disabled {
		opacity: 0.7;
		cursor: not-allowed;
	}

	.auth .error,
	.auth .success {
		text-align: center;
		font-size: 13px;
		margin: -2px 0;
	}

	.auth .error {
		color: var(--color-danger);
	}

	.auth .success {
		color: var(--color-success);
	}

	.auth .show {
		display: flex;
		align-items: center;
		align-self: flex-start;
		line-height: 1;
		gap: 8px;
		margin-top: 4px;
		font-size: 0.85rem;
		font-weight: 400;
		color: var(--color-neutral);
		cursor: pointer;
		user-select: none;
	}

	.auth .show input {
		appearance: none;
		-webkit-appearance: none;
		display: grid;
		place-content: center;
		width: 18px;
		height: 18px;
		padding: 0;
		margin: 0;
		background: transparent;
		border: 1.5px solid var(--color-neutral);
		border-radius: 5px;
		cursor: pointer;
		transition: border-color 0.15s ease;
	}

	.auth .show input::after {
		content: '';
		width: 4px;
		height: 9px;
		margin-top: -2px;
		border: solid var(--color-primary);
		border-width: 0 2px 2px 0;
		transform: rotate(45deg) scale(0);
		transition: transform 0.12s ease;
	}

	.auth .show input:checked {
		background: var(--color-primary);
		border-color: var(--color-primary);
	}

	.auth .show input:checked::after {
		border-color: var(--color-on-dark);
		transform: rotate(45deg) scale(1);
	}

	.auth .show input:hover {
		border-color: var(--color-link);
	}

	.auth .show input:focus-visible {
		outline: 2px solid var(--color-link);
		outline-offset: 2px;
	}

	.auth .btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		margin-top: 30px;
		padding: 14px 20px;
		border: none;
		border-radius: 12px;
		background-color: var(--color-primary);
		color: var(--color-on-dark);
		font-weight: 600;
		text-decoration: none;
		cursor: pointer;
		transition: filter 0.15s ease;
	}

	.auth .btn:hover:not(:disabled) {
		filter: brightness(1.1);
	}

	.auth .btn:focus-visible {
		outline: 2px solid var(--color-on-dark);
		outline-offset: 2px;
	}

	.auth .btn:disabled {
		background-color: var(--color-border);
		color: var(--color-neutral);
		cursor: not-allowed;
	}
</style>
