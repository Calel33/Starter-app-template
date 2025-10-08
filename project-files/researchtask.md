### Research Phase
### Phase 2: Project Context Gathering
**Goal:** Gather project context and code structure

**Process:**
1. Examine current codebase structure
2. Identify files and modules that might be impacted
3. Map dependencies between frontend, backend, database, and APIs
4. Understand existing patterns and conventions
5. Assess current architecture and tech stack

**Checklist:**
- [ ] Identify files and modules that might be impacted
- [ ] Highlight dependencies between frontend, backend, database, and APIs
- [ ] Document existing patterns and conventions
- [ ] Map current architecture

**Output:** Comprehensive project task context analysis

2.2 Knowledge Base Search (if instructed)

**2.2.1 Archon RAG Search**
If Archon RAG is available and relevant:

Use mcp__archon__rag_get_available_sources() to see available documentation
Search for relevant patterns: mcp__archon__rag_search_knowledge_base(query="...")
Find code examples: mcp__archon__rag_search_code_examples(query="...")
Focus on implementation patterns, best practices, and similar features

**2.2.2 DeepWiki Documentation Search**
If DeepWiki is available and relevant:

Use mcp_deepwiki_read_wiki_structure(repoName="owner/repo") to explore repository documentation structure
Read comprehensive docs: mcp_deepwiki_read_wiki_contents(repoName="owner/repo") for complete documentation
Ask specific questions: mcp_deepwiki_ask_question(repoName="owner/repo", question="...")
Focus on understanding project architecture, API patterns, and implementation details

**2.2.3 OctoCode GitHub Search**
If OctoCode is available and relevant:

Search repositories: mcp_octocode_githubSearchRepositories(queries=[...]) for finding similar projects
Search code patterns: mcp_octocode_githubSearchCode(queries=[...]) for implementation examples
Explore repository structure: mcp_octocode_githubViewRepoStructure(queries=[...]) for project organization
Fetch specific files: mcp_octocode_githubGetFileContent(queries=[...]) for detailed code analysis
Search commits/PRs: mcp_octocode_githubSearchCommits(...) and mcp_octocode_githubSearchPullRequests(...) for change history
Find packages: mcp_octocode_packageSearch(...) for dependency research
Focus on real-world implementations, best practices, and community solutions

**Output:** 
Comprehensive project task context analysis: taskcontext{task_name}.md
Research.md: should be named RESEARCH{task_name}.md

## 📋 Research MD File Structure

### **1. Executive Summary**
- Task overview, key findings, recommendations

### **2. Project Context**
- Current architecture, impacted files, existing patterns

### **3. External Research**
- Archon RAG, DeepWiki, OctoCode findings

### **4. Code Examples & Patterns** ⭐ **CRITICAL**
- **Working code snippets** (not pseudocode)
- **Multiple implementation approaches**
- **Complete TypeScript examples**
- **Database schema patterns**
- **Component patterns**
- **API integration patterns**
- **Testing patterns**

### **5. Technical Analysis**
- Implementation approaches, pros/cons, performance, security

### **6. Integration Points**
- Database changes, API endpoints, UI components, auth

### **7. Next Steps**
- Implementation plan, success criteria

## 🎯 Research Quality Requirements

**Code Examples Must Include:**
- [ ] **Working code snippets** - Actual runnable examples
- [ ] **Multiple approaches** - Different ways to solve the problem
- [ ] **Error handling** - Proper error handling patterns
- [ ] **TypeScript types** - Full type definitions
- [ ] **Integration examples** - How components work together
- [ ] **Testing patterns** - How to test the implementation

**Minimum Requirements:**
- [ ] **3+ code examples** per major approach
- [ ] **Complete working examples** - Not just snippets
- [ ] **Context explanation** - Why each pattern is used
- [ ] **Comparison analysis** - Pros/cons of each approach

