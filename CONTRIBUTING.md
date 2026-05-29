# Contributing

Thank you for improving this embedded systems project. Keep contributions focused on the documented Raspberry Pi 4, MPU6050, QNX Neutrino RTOS, I2C, and C/C++ acquisition workflow.

## Guidelines

- Keep changes technically accurate and reproducible on the documented hardware setup.
- Do not commit generated binaries, QNX images, IDE metadata, or local machine configuration.
- Document wiring, register choices, build steps, and console output when changing embedded behavior.
- Prefer small, focused commits with clear messages.
- Test I2C communication, WHO_AM_I reads, and console output after source-code changes.
- Include sample output or notes in `results/` when behavior changes.

## Suggested Pull Request Checklist

- The change is scoped to the IMU/QNX project.
- Build artifacts and local files are excluded.
- Documentation is updated when hardware, software, or usage changes.
- Results are supported by observed console output or clearly identified test notes.

