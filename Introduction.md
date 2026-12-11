# Introduction to RNA-seq Quality Control

## 1. What is RNA Sequencing (RNA-seq)?

RNA sequencing (RNA-seq) is a next-generation sequencing (NGS) technique used to study gene expression by analyzing RNA molecules in a biological sample.

It helps researchers understand which genes are expressed and at what levels.

## 2. What is a FASTQ File?

FASTQ is a file format used to store sequencing reads along with their corresponding quality scores.

Each FASTQ read contains four lines:
- Sequence identifier
- Nucleotide sequence
- Separator line
- Quality score characters

## 3. Why is Quality Control Important?

Quality control (QC) is an essential step in RNA-seq data analysis.

It helps identify:
- Low-quality sequencing reads
- Adapter contamination
- GC content abnormalities
- Sequence duplication
- Other potential sequencing issues

## 4. What is FastQC?

FastQC is a widely used bioinformatics tool for assessing the quality of high-throughput sequencing data.

It generates reports containing different quality control modules to help evaluate sequencing data.

## 5. Understanding Phred Quality Scores

Phred quality scores indicate the probability of an incorrect base call during sequencing.

Higher Phred scores indicate greater confidence in the base call.

For example:
- Q20 represents 99% base-calling accuracy.
- Q30 represents 99.9% base-calling accuracy.

## 6. Project Objective

The objective of this repository is to document practical learning and workflows related to RNA-seq data quality assessment using bioinformatics tools such as FastQC.

## Tools Used
- FastQC
- FASTQ files

## Learning Status

This repository documents my practical learning journey in RNA-seq quality control and bioinformatics data analysis.
