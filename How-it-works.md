## Prelude

As mentioned previously, this project consists of a simple Dagster pipeline that will fetch data from an API and save it as a CSV file.

Before we dive into the implementation, it's important we go over a few [concepts](#concepts) from Dagster. If you're already familiar with'em, please jump to the [implementation](#implementation) section.

## Concepts

In this section, I'll go over a few core concepts of Dagster. I won't be too long about it and I do recommend the [Dagster Docs](https://docs.dagster.io/), they're really clear and succinct.

### What is Dagster?

From their own homepage:
> Dagster is a data orchestrator for machine learning, analytics, and ETL

Using my own words, Dagster is a Python framework for writing, executing and debugging data pipelines based on DAGs (directed acyclic graphs). It's similar to other frameworks such as Airflow, Luigi and Prefect but, of course, has its own concepts. In the following subsections, I'll talk about them.

### Solids

The definition of solids in the Dagster documentation is very clear: "Solids are the functional unit of work in Dagster. A solid's responsibility is to read its inputs, perform an action, and emit outputs". You can kind of think about it as a task, it really works for me.

### Configuration schema

Besides inputs, a solid can have a configuration, which is specified by a schema.

Think of a solid that will greet newcomers to this repository:

- Should it say "Hi `<name>`"?
- Should it say "Welcome to this repository, `<name>`!"?
- What if I wanted to use this solid for another repository? Should I rewrite it?

Configurations allow solids to be more flexible and reusable. If we keep discussing this example, we could think about this solid containing a configurable `welcome_message` string and a `name` input. This would allow it to be used in any environment, just changing the configuration and input, no messing with code.

### SolidExecutionResult

Every solid, when executed, returns a `SolidExecutionResult`. This object can tell whether the execution succeeded, the output data from the solid and [much more](https://legacy-docs.dagster.io/0.8.6/_apidocs/execution).

### Pipelines

As expected, solids can be connected to each other building a pipeline, which is just a set of solids with explicit dependencies on each other. This is where the DAG concept comes in: the pipeline is nothing but a DAG. Of course, it has [awesome features](https://docs.dagster.io/concepts/solids-pipelines/pipelines) implemented by Dagster, but you get the idea.

## Implementation

asd