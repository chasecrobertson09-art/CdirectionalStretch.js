class Stretch {
  getInfo() {
    return {
      id: 'stretch',
      name: 'Stretch',
      blocks: [{
        opcode: 'stretch',
        blockType: Scratch.BlockType.COMMAND,
        text: 'stretch X [X] Y [Y]',
        arguments: {
          X: { type: Scratch.ArgumentType.NUMBER, defaultValue: 100 },
          Y: { type: Scratch.ArgumentType.NUMBER, defaultValue: 100 }
        }
      }]
    };
  }

  stretch(args, util) {
    const d = util.target.drawable;
    if (!d) return;

    const sx = args.X / 100;
    const sy = args.Y / 100;

    util.target.setXY(
      util.target.x + (sx - 1) * 50,
      util.target.y + (sy - 1) * 50
    );

    d.scaleX = Math.abs(sx);
    d.scaleY = Math.abs(sy);
    d.markDirty();
  }
}

Scratch.extensions.register(new Stretch());
