> **Spec Layer:** Decision | [Spec Index](README.md)

# Decision: Authentication

---

## Social Login Providers

Supported OAuth providers: **Google**, **Microsoft**, **Apple**.

**Why:** These three cover the vast majority of user accounts across consumer and enterprise contexts. Apple Sign-In is required for iOS App Store distribution.

---

## Email / Password

Email and password login is supported alongside social providers.

**Why:** Some users prefer not to use social accounts, or are logging into a work account where a personal provider (Google/Apple) is not appropriate.

---

## Multi-Factor Authentication (MFA)

MFA is supported and can be required per account.

**Why:** Task lists can contain sensitive personal and work data. MFA significantly reduces risk from credential compromise.
