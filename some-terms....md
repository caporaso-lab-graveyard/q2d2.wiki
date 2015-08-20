study contains
 - input files 
 - output files (can also be input files for other analysis)
 - one dashboard (knows how to figure out what files exist, and what analyses can therefore be run)

workflow (a markdown file)
 - takes input files
 - generates zero or more output files

jobs are instances of workflows (an Jupyter Notebook)

on the filesystem... 
 - study will be a directory
 - each job is a sub-directory, user names their jobs
 - files live in the directory of the job that created them (dashboard gets a directory too)
 - no deleting or renaming of jobs (for the moment; this obviously must exist)

need a workflow table, which knows about...
 - workflow markdown
 - workflow inputs
 - workflow outputs

need a job table, which knows about...
 - jobs that have been run
 - workflow that each job is an instance of (links into workflow table) 
