# regspec-codegen

> 🚧 **In development.** The checklist below shows what is built so far.

Generates register-access code and tests from one YAML register specification. It's the same idea as the register flows used in SoC design and verification: a single source of truth, from which C headers, software APIs and tests are generated.

## Scope
- **Input:** a YAML register spec (blocks, registers, offsets, fields, reset values, access types)
- **Outputs:**
  - C header with register offsets, field masks/shifts and access macros
  - Python register/memory access API
  - Auto-generated register tests covering **4 access types**: reset value, RW, RO, W1C
- **Validation:** rejects overlapping fields and misaligned offsets before any code is generated
- **Example target:** a 32-bit DMA engine register model

## Roadmap
- [ ] YAML schema + example `dma.yaml`
- [ ] Spec loader and validation (overlaps, alignment, field width, reset fits field)
- [ ] C header generator
- [ ] Python access-API generator
- [ ] Register test generator (reset / RW / RO / W1C)
- [ ] Run generated C tests on QEMU via riscv-baremetal-framework
- [ ] One command: `python -m regspec gen dma.yaml -o out/`
- [ ] Unit tests + CI

## Usage (planned)
```sh
python -m regspec gen examples/dma.yaml -o out/
```
