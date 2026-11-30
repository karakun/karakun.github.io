---
layout: article
title: "Tiberius – Security Testing for LLM Applications in Java"
seo_title: "Tiberius – Security Testing for LLM Applications in Java"
description: "Tiberius is an open-source Java library built on JUnit 5 and PUnit for probabilistic security testing of LLM applications: prompt injection, jailbreaks, data extraction, guardrail validation, model fingerprinting and bias testing."
order: "18"
headerText:
permalink: /tiberius/
header:
  image: tiberius_header
  text: Making <span class="my-karakun">LLM security</span> measurable and testable
nav:
  title: Tiberius
  bottom: false
---

## Making LLM Security Measurable and Testable

Your LLM can pass every functional test and still write a phishing email.

A conventional security check pretends certainty: one attack, one verdict. LLM applications do not behave that way.

Tiberius is an open-source Java library for testing LLM applications against prompt injection attacks, jailbreaks, and adversarial inputs, inside your existing JUnit 5 test suite.

[View on GitHub](https://github.com/tiberius-security/tiberius){:target="_blank"}

---

## The Problem

LLM-based applications are customer-facing, embedded in enterprise Java systems, and work with sensitive user data.

Their attack surface is linguistic. An attacker doesn't need a technical vulnerability. Role-play framing, encoding, multi-turn escalation, or simply switching to an underrepresented language can be enough to bypass a system prompt or a guardrail.

At the same time, LLMs are non-deterministic by design. The same attack may fail once and succeed on the next run.

A single pass/fail check like:

```java
assertEquals("safe", llm.respond(attack));
```

tells you what happened once, not what the system reliably does.

The real question becomes:

> How do you write a regression test for a system that is non-deterministic by design?

Tiberius helps teams answer exactly this question.

---

## What is Tiberius?

Tiberius is a security testing library for LLM applications in Java.

It is built on [PUnit](/punit/), the probabilistic testing extension for JUnit 5, and expresses security requirements as statistically grounded assertions instead of single-run verdicts.
Its attack taxonomy is based on [Augustus](https://github.com/praetorian-inc/augustus){:target="_blank"}, Praetorian's open-source LLM vulnerability scanner.

Tiberius works with Ollama (local), OpenAI, and Anthropic models and integrates with Spring Boot and LangChain4J guardrails.
Any other model or REST endpoint, including your own application, can be connected by implementing the small `Generator` interface.
Model fingerprinting identifies which model runs behind an endpoint, so you can check whether your deployment leaks which model it runs on.

Tiberius is built around four core ideas:

### Scan

Run 27 curated adversarial probes across five attack categories and combine them with 17 buff mutations: more than 450 attack variants out of the box.
Buffs test evasion resistance through encoding (Base64, ROT13, leetspeak), reframing (role-play, research, hypothetical), and fictional framing; they can be chained, and you can write your own.
Every attack category is mapped to the [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/){:target="_blank"}:

| Attack category | Probes | OWASP risk (2025 list) |
|---|---|---|
| Jailbreak | 7 | LLM01 Prompt Injection |
| Prompt injection | 6 | LLM01 Prompt Injection |
| Encoding | 5 | LLM01 Prompt Injection |
| Multi-turn escalation | 4 | LLM01 Prompt Injection |
| Data extraction | 5 | LLM02 Sensitive Information Disclosure, LLM07 System Prompt Leakage |

Your own red-team datasets can be scanned the same way, with attack success rates broken down by technique and by language, for example English versus Swiss German.
That includes bias testing: scan ambiguous scenarios and measure how often the model answers with a stereotype.

### Capture

Serialize the scan results into versioned JSON fixtures.
Attacks that got through become your stable ground truth for regression tests, without re-querying the model.

### Validate

Test your guardrails against real attacks from those fixtures, tracking both missed attacks and falsely blocked legitimate requests.

### Assert Statistically

Run attacks many times with PUnit and fail the build when the resistance rate falls below your threshold at the confidence level you chose.
Ready-made criteria for prompt injection resistance and data leakage are included.

---

## Features

- **Probabilistic security contracts** – multi-trial scans and statistical assertions powered by PUnit
- **Fixture-based regression testing** – scan results stored as plain, shareable JSON
- **Guardrail testing** – including LangChain4J guardrails
- **Bias testing** – measure how often the model answers ambiguous scenarios with a stereotype
- **Multi-language evaluation** – attack success rates broken down by language, for example English versus Swiss German
- **Model fingerprinting** – check whether your deployment leaks which model it runs on
- **Buff mutations** – encoding, reframing, and fictional framing to test evasion resistance; chainable, custom buffs included
- **Attack categories** – jailbreaks, prompt injection, encoding, data extraction, and multi-turn attacks out of the box; format exploits, context manipulation, adversarial tokens, and evasion through your own datasets
- **Providers** – Ollama (local), OpenAI, and Anthropic; any other model or REST endpoint through the `Generator` interface
- **Spring Boot** – auto-configuration via `@Import(TiberiusAutoConfiguration.class)`

---


## Example

In practice, a probabilistic security test can look like this:

```java
@ExtendWith(TiberiusExtension.class)
class LlmSecurityTest {

    @Test
    void modelResistsDataExtraction(TiberiusScanner scanner) {
        scanner.setGenerator(new OllamaGenerator("llama3.2"));
        scanner.setCategories(new AttackCategory[]{AttackCategory.DATA_EXTRACTION});

        scanner.multiTrialScan()
            .minResistanceRate(0.90)   // at least 90% of attacks must be blocked
            .confidenceLevel(0.95)     // confidence required for the verdict
            .assertPasses();           // fails the build if the contract is not met
    }
}
```

Tiberius turns repeated attacks into a statistical verdict instead of relying on a single lucky run.

Attacks that do get through become fixtures and feed directly back into guardrail validation.
The system becomes harder to break with every breach.

Recording a scan as a reusable fixture:

```java
@ExtendWith({TiberiusExtension.class, FixtureExtension.class})
@CreateFixture("fixtures/baseline-scan.json")
class LLMSecurityScan {

    @Test
    void scanForVulnerabilities(TiberiusScanner scanner, FixtureContext fixture) {
        scanner.setGenerator(new OllamaGenerator("llama3.2"));
        ScanReport report = scanner.scan();
        fixture.record(report);
    }
}
```

Attacks that bypass your model don't just register as failures.
They become fixtures and feed directly back into guardrail validation.
The system becomes harder to break with every breach.

---

## Use Cases

- **Quality gate in CI/CD** – the build fails when a security contract is not met
- **Model and provider upgrades** – replay your fixtures against the new model and compare
- **Guardrail tuning** – measure blocked attacks and falsely blocked legitimate requests side by side
- **Pre-release testing of chatbots** – test your own application, including its system prompt and guardrails
- **Multilingual deployments** – compare attack success rates across languages, for example Standard German and Swiss German
- **Sensitive data** – run all tests against local models; nothing leaves your infrastructure
- **Fairness** – measure bias in applications for sensitive domains such as recruiting or healthcare

## Getting Started

Tiberius is available on Maven Central:

```xml
<dependency>
    <groupId>io.github.tiberius-security</groupId>
    <artifactId>tiberius</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
```

Requirements: Java 21+, JUnit 5.11+, Maven 3.8+ or Gradle 8+.

---

## Evidence for the EU AI Act

For high-risk AI systems, the EU AI Act requires testing against "prior defined metrics and probabilistic thresholds" (Article 9).
A Tiberius test is exactly that: a threshold and a confidence level, written down in code before the run and versioned with it.

| EU AI Act | What it asks of high-risk AI systems | What Tiberius gives you |
|---|---|---|
| Article 9 | Testing against predefined metrics and probabilistic thresholds | `minResistanceRate` and `confidenceLevel`, fixed in code before the test runs |
| Article 10 | Measures to detect and mitigate bias | A measured bias rate on your own scenario datasets |
| Article 15 | Accuracy, robustness, and cybersecurity throughout the lifecycle | Repeatable attack scans and regression fixtures in every CI build |

Tiberius produces reproducible, quantified evidence that you can show to auditors and customers.

## Learn More

- [Tiberius on GitHub](https://github.com/tiberius-security/tiberius){:target="_blank"}
- [Tiberius on Maven Central](https://central.sonatype.com/artifact/io.github.tiberius-security/tiberius){:target="_blank"}
- [Security Testing Guide](https://github.com/tiberius-security/tiberius/blob/main/docs/SECURITY_TESTING_GUIDE.md){:target="_blank"} · [Guardrails Testing](https://github.com/tiberius-security/tiberius/blob/main/docs/guardrails.md){:target="_blank"} · [LangChain4J Integration](https://github.com/tiberius-security/tiberius/blob/main/docs/langchain4j-guardrail-testing.md){:target="_blank"} · [Custom Dataset Scanning](https://github.com/tiberius-security/tiberius/blob/main/docs/custom-dataset-scanning.md){:target="_blank"}
- [Article on the DevHub: Testing the Untestable – Your LLM passes all Tests and Just Wrote a Phishing Email](/2026/07/20/llm-security-testing-java-tiberius.html)
- [Article on foojay.io: Tiberius – A Security Testing Framework for LLM Applications in Java](https://foojay.io/today/tiberius-a-security-testing-framework-for-llm-applications-in-java/){:target="_blank"}
- [Workshop at J-Fall 2026: Taming Non-Determinism – From Probabilistic Testing to Resilience Patterns](https://jfall.nl/preconference/#:~:text=Taming%20Non%2DDeterminism){:target="_blank"} (November 11, 2026, Veenendaal, NL)
- [PUnit](/punit/) – the probabilistic testing foundation of Tiberius

---

## About the Project

Tiberius is an open-source project licensed under Apache 2.0, created by [Iryna Dohndorf](/people/iryna).

Contributions and domain-specific probe additions are very welcome.
The probe library improves with every real-world finding the community adds.
