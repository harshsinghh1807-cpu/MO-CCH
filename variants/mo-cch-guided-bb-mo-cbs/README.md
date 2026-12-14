# MO-CCH Guided BB-MO-CBS

This C++ implementation applies MO-CCH, a multi-objective cardinal-conflict heuristic, to exact Binary Branching Multi-Objective Conflict-Based Search for multi-objective multi-agent path finding (MO-MAPF). It estimates the cost increase required by each conflict branch and uses vector lower bounds to guide the search.

## How MO-CCH guides exact search
- **Conflict Analysis & Cardinal Conflict Selection (Algorithm 6)**: Analyzes conflicting agent pairs to estimate branch cost increments $\Delta_x[o] = \max(0, s - \text{Ideal}_o)$ for each objective using single-objective cheapest path search under constraints. Identifies cardinal pairs and forms subset $M$ of size up to $K$.
- **Heuristic Bounding Sets ($Full_k, S_k, S_l$)**: Computes $2^{|M|}$ combinations of bounding vectors, extracts non-dominated bounds $S_k$, and prunes dominated high-level nodes using known solutions $C$.
- **Lexicographical Key Updating**: Dynamically updates search keys $key' = \text{lexmax}(g_{k,rep}, \text{lexmin}(S_k))$ and pushes back to OPEN if bounded cost increases.
- **Child Pruning (Line 29)**: Computes child side bounding set $S_l$ and skips low-level searches entirely if $S_l$ is covered by $C$.

The code is distributed for academic and non-commercial use.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Requirements

* We use CMake (3.16.3) and Make (4.2.1) on Ubuntu 20.04 to compile the code. Lower or higher version may also work. 
* We use C++11. Lower or higher version of C++ may also work.
* We massively use C++ STL, which is very common in C++ programming nowadays. We do not use any third-party libraries, and this package should be straightfoward to compile by following the instructions below.

## Project structure

* `README.md` - This file
* `cpp/source/` - Contains the path planning source code
* `cpp/test/` - Contains example code for MO-CBS algorithms
* `cpp/include/` - Contains header files

## Build and run

From this variant folder (`variants/mo-cch-guided-bb-mo-cbs/` in the combined repository), configure and build with:

```sh
cmake -S cpp -B build
cmake --build build -j
```

Run the example executable from the variant folder:

```sh
./build/test_bb_mocbs
```

The example shows how to use the code.

## Notes

* For some historical reason, the classes related to BB-MO-CBS is often named with "NB" where NB stands for node-based. This name "Node-Based" is no more used and the real name should be Binary Branching (BB).
